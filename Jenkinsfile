import groovy.json.JsonOutput

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '30'))
    }

    environment {
        NEXUS_URL = 'http://nexus:8081'
        NEXUS_CREDENTIALS = 'nexus-automation-creds'
        NEXUS_API = '/service/rest/v1'
    }

    parameters {
        string(
            name: 'REPO_NAME',
            defaultValue: '',
            description: 'Unique repository name (e.g. SYF-LOCAL)'
        )

        choice(
            name: 'REPO_FORMAT',
            choices: [
                'maven', 'npm', 'nuget', 'docker', 'pypi',
                'raw', 'helm', 'apt', 'alpine',
                'ansiblegalaxy', 'cargo', 'composer',
                'conan', 'conda', 'go', 'oci', 'pub',
                'r', 'rubygems', 'swift', 'terraform',
                'yum', 'gitlfs', 'cocoapods',
                'huggingface', 'p2'
            ],
            description: 'Select repository format'
        )

        choice(
            name: 'REPO_TYPE',
            choices: ['hosted', 'proxy', 'group'],
            description: 'Select repository type'
        )

        string(
            name: 'BLOB_STORE',
            defaultValue: 'default',
            description: 'Target Nexus blob store name'
        )

        string(
            name: 'GROUP_MEMBERS',
            defaultValue: '',
            description: 'Required if Type = group: comma-separated member repositories (e.g. maven-releases,maven-central)'
        )

        string(
            name: 'REMOTE_URL',
            defaultValue: '',
            description: 'Required if Type = proxy: upstream remote URL (e.g. https://repo1.maven.org/maven2/)'
        )

        choice(
            name: 'WRITE_POLICY',
            choices: ['ALLOW_ONCE', 'ALLOW', 'DENY'],
            description: 'Used if Type = hosted: deployment write policy'
        )

        choice(
            name: 'MAVEN_VERSION_POLICY',
            choices: ['RELEASE', 'SNAPSHOT', 'MIXED'],
            description: 'Used if Format = maven: version policy'
        )

        booleanParam(
            name: 'REQUIRE_APPROVAL',
            defaultValue: true,
            description: 'Require approval before creating repository'
        )
    }

    stages {

        stage('Initialize') {
            steps {
                script {
                    echo 'Starting universal Nexus repository automation'
                    echo "Repository: ${params.REPO_NAME}"
                    echo "Format: ${params.REPO_FORMAT}"
                    echo "Type: ${params.REPO_TYPE}"
                }
            }
        }

        stage('Validate Parameters') {
            steps {
                script {
                    def repoName = params.REPO_NAME?.trim()
                    def blobStore = params.BLOB_STORE?.trim() ?: 'default'

                    if (!repoName) {
                        error('Repository name is mandatory')
                    }

                    if (!repoName.matches('[a-zA-Z0-9][a-zA-Z0-9._-]*')) {
                        error('Invalid repository name')
                    }

                    def members = params.GROUP_MEMBERS
                        .split(',')
                        .collect { it.trim() }
                        .findAll { it }

                    if (params.REPO_TYPE == 'group' && members.isEmpty()) {
                        error('GROUP_MEMBERS is mandatory when REPO_TYPE is group (comma-separated list)')
                    }

                    def remoteUrl = params.REMOTE_URL?.trim()
                    if (params.REPO_TYPE == 'proxy') {
                        if (!remoteUrl) {
                            error('REMOTE_URL is mandatory when REPO_TYPE is proxy')
                        }
                        if (!(remoteUrl.startsWith('https://') || remoteUrl.startsWith('http://'))) {
                            error("REMOTE_URL must start with http:// or https:// (got: ${remoteUrl})")
                        }
                    }

                    def payload = [
                        name   : repoName,
                        online : true,
                        storage: [
                            blobStoreName              : blobStore,
                            strictContentTypeValidation: true
                        ]
                    ]

                    if (params.REPO_TYPE == 'hosted') {
                        payload.storage.writePolicy = params.WRITE_POLICY
                    } else if (params.REPO_TYPE == 'proxy') {
                        payload.proxy = [
                            remoteUrl     : remoteUrl,
                            contentMaxAge : 1440,
                            metadataMaxAge: 1440
                        ]
                        payload.negativeCache = [
                            enabled   : true,
                            timeToLive: 1440
                        ]
                        payload.httpClient = [
                            blocked  : false,
                            autoBlock: true
                        ]
                    } else if (params.REPO_TYPE == 'group') {
                        payload.group = [
                            memberNames: members
                        ]
                    }

                    switch (params.REPO_FORMAT) {
                        case 'maven':
                            payload.maven = [
                                versionPolicy     : params.MAVEN_VERSION_POLICY,
                                layoutPolicy      : 'STRICT',
                                contentDisposition: 'INLINE'
                            ]
                            break
                        case 'docker':
                            payload.docker = [
                                v1Enabled     : false,
                                forceBasicAuth: true
                            ]
                            if (params.REPO_TYPE == 'hosted') {
                                payload.docker.pathEnabled = false
                            }
                            break
                        case 'apt':
                            payload.apt = (params.REPO_TYPE == 'proxy')
                                ? [distribution: 'focal', flat: false]
                                : [distribution: 'focal']
                            break
                        case 'yum':
                            if (params.REPO_TYPE == 'hosted') {
                                payload.yum = [
                                    repodataDepth: 0,
                                    deployPolicy : 'PERMISSIVE'
                                ]
                            }
                            break
                        case 'raw':
                            if (params.REPO_TYPE == 'hosted') {
                                payload.raw = [contentDisposition: 'ATTACHMENT']
                            }
                            break
                    }

                    writeFile(
                        file: 'repository-payload.json',
                        text: JsonOutput.prettyPrint(JsonOutput.toJson(payload)) + '\n'
                    )

                    echo 'Parameter validation and payload build successful'
                }
            }
        }

        stage('Check Nexus Connectivity') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: env.NEXUS_CREDENTIALS,
                            usernameVariable: 'NEXUS_USER',
                            passwordVariable: 'NEXUS_PASS'
                        )
                    ]) {
                        def status = sh(
                            script: '''
                                set +x
                                curl -sS \
                                  --connect-timeout 10 \
                                  --max-time 30 \
                                  -u "$NEXUS_USER:$NEXUS_PASS" \
                                  -o /dev/null \
                                  -w "%{http_code}" \
                                  "$NEXUS_URL/service/rest/v1/status"
                            ''',
                            returnStdout: true
                        ).trim()

                        if (status != '200') {
                            error("Nexus connection failed: HTTP ${status}")
                        }

                        echo 'Nexus connection successful'
                    }
                }
            }
        }

        stage('Check Existing Repository') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: env.NEXUS_CREDENTIALS,
                            usernameVariable: 'NEXUS_USER',
                            passwordVariable: 'NEXUS_PASS'
                        )
                    ]) {
                        def status = sh(
                            script: '''
                                set +x
                                curl -sS \
                                  --connect-timeout 10 \
                                  --max-time 30 \
                                  -u "$NEXUS_USER:$NEXUS_PASS" \
                                  -o repositories.json \
                                  -w "%{http_code}" \
                                  "$NEXUS_URL/service/rest/v1/repositories"
                            ''',
                            returnStdout: true
                        ).trim()

                        if (status != '200') {
                            error('Unable to retrieve existing repositories')
                        }

                        def exists = sh(
                            script: '''
                                set +x
                                python3 -c '
import json, sys
with open("repositories.json", encoding="utf-8") as f:
    repos = json.load(f)
target = sys.argv[1]
sys.exit(0 if any(r.get("name") == target for r in repos) else 1)
' "''' + params.REPO_NAME.trim() + '''"
                            ''',
                            returnStatus: true
                        ) == 0

                        if (exists) {
                            error("Repository already exists: ${params.REPO_NAME}")
                        }

                        echo 'Repository name is available'
                    }
                }
            }
        }

        stage('Validate Blob Store') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: env.NEXUS_CREDENTIALS,
                            usernameVariable: 'NEXUS_USER',
                            passwordVariable: 'NEXUS_PASS'
                        )
                    ]) {
                        def status = sh(
                            script: '''
                                set +x
                                curl -sS \
                                  --connect-timeout 10 \
                                  --max-time 30 \
                                  -u "$NEXUS_USER:$NEXUS_PASS" \
                                  -o blobstores.json \
                                  -w "%{http_code}" \
                                  "$NEXUS_URL/service/rest/v1/blobstores"
                            ''',
                            returnStdout: true
                        ).trim()

                        if (status != '200') {
                            error('Unable to retrieve blob stores')
                        }

                        def blobStoreValid = sh(
                            script: '''
                                set +x
                                python3 -c '
import json, sys
with open("repository-payload.json", encoding="utf-8") as f:
    payload = json.load(f)
blob_name = payload["storage"]["blobStoreName"]
with open("blobstores.json", encoding="utf-8") as f:
    stores = json.load(f)
if not any(s.get("name") == blob_name for s in stores):
    sys.stderr.write(f"Blob store does not exist: {blob_name}\\n")
    sys.exit(1)
print(blob_name)
'
                            ''',
                            returnStdout: true
                        ).trim()

                        if (!blobStoreValid) {
                            error('Blob store validation failed')
                        }

                        echo "Blob store verified: ${blobStoreValid}"
                    }
                }
            }
        }

        stage('Validate Proxy URL') {
            when {
                expression {
                    params.REPO_TYPE == 'proxy'
                }
            }
            steps {
                script {
                    def remoteUrl = params.REMOTE_URL?.trim()
                    def status = withEnv([
                        "REMOTE_URL=${remoteUrl}",
                        "REPO_FORMAT=${params.REPO_FORMAT}"
                    ]) {
                        sh(
                            script: '''
                                set +x
                                TEST_URL="$REMOTE_URL"
                                if [ "$REPO_FORMAT" = "docker" ]; then
                                    TEST_URL="${REMOTE_URL%/}/v2/"
                                fi
                                curl --disable --silent --show-error \
                                  --head --location \
                                  --connect-timeout 10 \
                                  --max-time 20 \
                                  -o /dev/null \
                                  -w "%{http_code}" \
                                  "$TEST_URL" || echo "000"
                            ''',
                            returnStdout: true
                        ).trim()
                    }

                    echo "Upstream proxy check for ${remoteUrl}: HTTP ${status}"

                    def validStatuses = (params.REPO_FORMAT == 'docker') ? ['200', '401'] : ['200']
                    if (!(status in validStatuses)) {
                        error("Proxy URL validation failed for '${remoteUrl}' (HTTP ${status}). Expected: ${validStatuses}")
                    }

                    echo "Proxy URL verified: ${remoteUrl}"
                }
            }
        }

        stage('Production Approval') {
            when {
                expression {
                    params.REQUIRE_APPROVAL
                }
            }

            steps {
                script {
                    input(
                        message: """
Approve Nexus repository creation?

Name: ${params.REPO_NAME}
Format: ${params.REPO_FORMAT}
Type: ${params.REPO_TYPE}
Blob Store: ${params.BLOB_STORE}
${params.REPO_TYPE == 'proxy' ? "Remote URL: ${params.REMOTE_URL}" : ''}
""",
                        ok: 'Approve',
                        submitter: 'admin'
                    )
                }
            }
        }

        stage('Create Repository') {
            steps {
                script {
                    def endpoint =
                        "${env.NEXUS_URL}${env.NEXUS_API}/repositories/${params.REPO_FORMAT}/${params.REPO_TYPE}"

                    withCredentials([
                        usernamePassword(
                            credentialsId: env.NEXUS_CREDENTIALS,
                            usernameVariable: 'NEXUS_USER',
                            passwordVariable: 'NEXUS_PASS'
                        )
                    ]) {
                        def status = sh(
                            script: """
                                set +x
                                curl -sS \
                                  --connect-timeout 10 \
                                  --max-time 60 \
                                  -u "\$NEXUS_USER:\$NEXUS_PASS" \
                                  -H "Content-Type: application/json" \
                                  -X POST \
                                  --data-binary @repository-payload.json \
                                  -o create-response.txt \
                                  -w "%{http_code}" \
                                  "${endpoint}"
                            """,
                            returnStdout: true
                        ).trim()

                        if (!(status in ['200', '201', '204'])) {
                            def response = fileExists('create-response.txt')
                                ? readFile('create-response.txt')
                                : 'No response returned'

                            error(
                                "Repository creation failed. HTTP ${status}. " +
                                response.take(2000)
                            )
                        }

                        echo 'Repository creation request successful'
                    }
                }
            }
        }

        stage('Verify Repository') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: env.NEXUS_CREDENTIALS,
                            usernameVariable: 'NEXUS_USER',
                            passwordVariable: 'NEXUS_PASS'
                        )
                    ]) {
                        def status = sh(
                            script: '''
                                set +x
                                curl -sS \
                                  --connect-timeout 10 \
                                  --max-time 30 \
                                  -u "$NEXUS_USER:$NEXUS_PASS" \
                                  -o verification.json \
                                  -w "%{http_code}" \
                                  "$NEXUS_URL/service/rest/v1/repositories"
                            ''',
                            returnStdout: true
                        ).trim()

                        if (status != '200') {
                            error('Repository verification request failed')
                        }

                        def repoUrl = sh(
                            script: '''
                                set +x
                                python3 -c '
import json, sys
with open("verification.json", encoding="utf-8") as f:
    repos = json.load(f)
name = sys.argv[1]
fmt = sys.argv[2]
rtype = sys.argv[3]
expected_fmt = "maven2" if fmt == "maven" else fmt
for r in repos:
    if r.get("name") == name and r.get("format") == expected_fmt and r.get("type") == rtype:
        print(r.get("url", ""))
        sys.exit(0)
sys.exit(1)
' "''' + params.REPO_NAME.trim() + '''" "''' + params.REPO_FORMAT + '''" "''' + params.REPO_TYPE + '''"
                            ''',
                            returnStdout: true
                        ).trim()

                        if (!repoUrl) {
                            error('Repository was not found after creation')
                        }

                        echo '===================================='
                        echo 'REPOSITORY CREATED SUCCESSFULLY'
                        echo '===================================='
                        echo "Name: ${params.REPO_NAME}"
                        echo "Format: ${params.REPO_FORMAT}"
                        echo "Type: ${params.REPO_TYPE}"
                        echo "URL: ${repoUrl}"
                        echo '===================================='
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Nexus repository automation completed successfully'
        }

        failure {
            echo 'Nexus repository automation failed. Check the logs.'
        }

        always {
            archiveArtifacts(
                artifacts: 'repository-payload.json',
                allowEmptyArchive: true
            )

            deleteDir()
        }
    }
}