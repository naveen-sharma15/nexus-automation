pipeline {
    agent any

    environment {
        NEXUS_URL = 'http://nexus:8081'
    }

    stages {
        stage('Validate & Check Existing') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-automation-creds',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        set -e
                        NAME="${REPO_NAME:-}"
                        TYPE="${REPO_TYPE:-hosted}"
                        URL="${REMOTE_URL:-}"
                        MEMBERS="${GROUP_MEMBERS:-}"

                        if [ -z "$NAME" ]; then
                            echo "ERROR: REPO_NAME is required"
                            exit 1
                        fi
                        if [ "$TYPE" = "proxy" ] && [ -z "$URL" ]; then
                            echo "ERROR: REMOTE_URL is required for proxy repos"
                            exit 1
                        fi
                        if [ "$TYPE" = "group" ] && [ -z "$MEMBERS" ]; then
                            echo "ERROR: GROUP_MEMBERS is required for group repos"
                            exit 1
                        fi

                        STATUS=$(curl -s -o /dev/null -w "%{http_code}" -u "$NEXUS_USER:$NEXUS_PASS" "${NEXUS_URL}/service/rest/v1/repositories/${NAME}")
                        if [ "$STATUS" = "200" ]; then
                            echo "Repository '${NAME}' already exists."
                            exit 1
                        fi
                    '''
                }
            }
        }

        stage('Create Nexus Repository') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-automation-creds',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        set -e
                        NAME="${REPO_NAME:-}"
                        FMT="${REPO_FORMAT:-maven2}"
                        TYPE="${REPO_TYPE:-hosted}"
                        BLOB="${BLOB_STORE:-default}"
                        CLEANUP="${CLEANUP_POLICY:-}"
                        WP="${WRITE_POLICY:-ALLOW_ONCE}"
                        URL="${REMOTE_URL:-}"
                        MEMBERS="${GROUP_MEMBERS:-}"
                        MVP="${MAVEN_VERSION_POLICY:-RELEASE}"
                        DIDX="${DOCKER_INDEX_TYPE:-HUB}"

                        API_FORMAT="$FMT"
                        if [ "$FMT" = "maven2" ]; then
                            API_FORMAT="maven"
                        fi

                        PAYLOAD=$(jq -n --arg name "$NAME" --arg blob "$BLOB" '{
                            name: $name,
                            online: true,
                            storage: {
                                blobStoreName: $blob,
                                strictContentTypeValidation: true
                            }
                        }')

                        if [ "$TYPE" = "hosted" ]; then
                            PAYLOAD=$(echo "$PAYLOAD" | jq --arg wp "$WP" '.storage.writePolicy = $wp')
                        elif [ "$TYPE" = "proxy" ]; then
                            PAYLOAD=$(echo "$PAYLOAD" | jq --arg url "$URL" '
                                .proxy = { remoteUrl: $url, contentMaxAge: 1440, metadataMaxAge: 1440 } |
                                .negativeCache = { enabled: true, timeToLive: 1440 } |
                                .httpClient = { blocked: false, autoBlock: true }
                            ')
                        elif [ "$TYPE" = "group" ]; then
                            PAYLOAD=$(echo "$PAYLOAD" | jq --arg members "$MEMBERS" '
                                .group = { memberNames: ($members | split(",") | map(sub("^ +"; "") | sub(" +$"; ""))) }
                            ')
                        fi

                        if [ -n "$CLEANUP" ] && [ "$TYPE" != "group" ]; then
                            PAYLOAD=$(echo "$PAYLOAD" | jq --arg cp "$CLEANUP" '.cleanup = { policyNames: [$cp] }')
                        fi

                        if [ "$API_FORMAT" = "maven" ] && [ "$TYPE" != "group" ]; then
                            PAYLOAD=$(echo "$PAYLOAD" | jq --arg vp "$MVP" '.maven = { versionPolicy: $vp, layoutPolicy: "STRICT" }')
                        elif [ "$API_FORMAT" = "docker" ]; then
                            PAYLOAD=$(echo "$PAYLOAD" | jq '.docker = { v1Enabled: false, forceBasicAuth: true }')
                            if [ "$TYPE" = "proxy" ]; then
                                PAYLOAD=$(echo "$PAYLOAD" | jq --arg idx "$DIDX" '.dockerProxy = { indexType: $idx }')
                            fi
                        fi

                        echo "Sending payload to ${NEXUS_URL}/service/rest/v1/repositories/${API_FORMAT}/${TYPE}:"
                        echo "$PAYLOAD" | jq .

                        HTTP_CODE=$(curl -s -o /tmp/nexus_resp.txt -w "%{http_code}" \
                            -u "$NEXUS_USER:$NEXUS_PASS" \
                            -H "Content-Type: application/json" \
                            -X POST "${NEXUS_URL}/service/rest/v1/repositories/${API_FORMAT}/${TYPE}" \
                            -d "$PAYLOAD")

                        echo "HTTP Status: ${HTTP_CODE}"
                        cat /tmp/nexus_resp.txt || true

                        if [ "$HTTP_CODE" != "201" ]; then
                            echo "Failed to create repository!"
                            exit 1
                        fi
                    '''
                }
            }
        }

        stage('Attach Repo to Group') {
            when {
                expression {
                    return params.REPO_TYPE != 'group' && params.ADD_TO_GROUP?.trim()
                }
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-automation-creds',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        set -e
                        NAME="${REPO_NAME:-}"
                        FMT="${REPO_FORMAT:-maven2}"
                        GRP_TARGET="${ADD_TO_GROUP:-}"

                        API_FORMAT="$FMT"
                        if [ "$FMT" = "maven2" ]; then
                            API_FORMAT="maven"
                        fi

                        GROUP_URL="${NEXUS_URL}/service/rest/v1/repositories/${API_FORMAT}/group/${GRP_TARGET}"

                        HTTP_GET=$(curl -s -o /tmp/group_get.json -w "%{http_code}" -u "$NEXUS_USER:$NEXUS_PASS" "$GROUP_URL")
                        if [ "$HTTP_GET" != "200" ]; then
                            echo "Failed to fetch group '${GRP_TARGET}' (HTTP ${HTTP_GET})"
                            cat /tmp/group_get.json || true
                            exit 1
                        fi

                        UPDATED_PAYLOAD=$(jq --arg repo "$NAME" '
                            {
                                name: .name,
                                online: .online,
                                storage: {
                                    blobStoreName: .storage.blobStoreName,
                                    strictContentTypeValidation: .storage.strictContentTypeValidation
                                },
                                group: {
                                    memberNames: (
                                        if (.group.memberNames | index($repo)) then
                                            .group.memberNames
                                        else
                                            (.group.memberNames + [$repo])
                                        end
                                    )
                                }
                            }
                            + (if .docker then {docker: .docker} else {} end)
                            + (if .raw then {raw: .raw} else {} end)
                        ' /tmp/group_get.json)

                        echo "Updating group ${GRP_TARGET}:"
                        echo "$UPDATED_PAYLOAD" | jq .

                        HTTP_PUT=$(curl -s -o /tmp/group_put.txt -w "%{http_code}" \
                            -u "$NEXUS_USER:$NEXUS_PASS" \
                            -H "Content-Type: application/json" \
                            -X PUT "$GROUP_URL" \
                            -d "$UPDATED_PAYLOAD")

                        echo "PUT HTTP Status: ${HTTP_PUT}"
                        if [ "$HTTP_PUT" != "204" ]; then
                            cat /tmp/group_put.txt || true
                            exit 1
                        fi
                    '''
                }
            }
        }
    }
}