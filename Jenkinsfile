
import groovy.json.JsonOutput
import groovy.json.JsonSlurperClassic

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(
            numToKeepStr: '30',
            artifactNumToKeepStr: '10'
        ))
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
            description: 'Unique repository name'
        )

        choice(
            name: 'REPO_FORMAT',
            choices: ['maven2'],
            description: 'Repository format supported by this pipeline'
        )

        choice(
            name: 'REPO_TYPE',
            choices: ['proxy', 'hosted', 'group'],
            description: 'Repository type'
        )

        string(
            name: 'BLOB_STORE',
            defaultValue: 'default',
            description: 'Existing Nexus blob store'
        )

        string(
            name: 'REMOTE_URL',
            defaultValue: 'https://repo.maven.apache.org/maven2/',
            description: 'Remote URL (Proxy only)'
        )

        choice(
            name: 'MAVEN_VERSION_POLICY',
            choices: ['RELEASE', 'SNAPSHOT', 'MIXED'],
            description: 'Maven version policy'
        )

        choice(
            name: 'WRITE_POLICY',
            choices: ['ALLOW_ONCE', 'ALLOW', 'DENY'],
            description: 'Hosted repository deployment policy'
        )

        text(
            name: 'GROUP_MEMBERS',
            defaultValue: '',
            description: 'Group members, comma separated. Group only.'
        )

        booleanParam(
            name: 'REQUIRE_APPROVAL',
            defaultValue: true,
            description: 'Require production approval before creation'
        )
    }

    stages {

        stage('Initialize') {
            steps {
                script {
                    echo '======================================'
                    echo 'NEXUS REPOSITORY AUTOMATION'
                    echo '======================================'

                    echo "Repository : ${params.REPO_NAME}"
                    echo "Format     : ${params.REPO_FORMAT}"
                    echo "Type       : ${params.REPO_TYPE}"
                    echo "Blob Store : ${params.BLOB_STORE}"

                    env.REPOSITORY_URL =
                        "${env.NEXUS_URL}/repository/${params.REPO_NAME}/"
                }
            }
        }

        stage('Validate Parameters') {
            steps {
                script {

                    if (!params.REPO_NAME?.trim()) {
                        error('REPO_NAME cannot be empty')
                    }

                    if (!(params.REPO_NAME ==~
                        /^[a-zA-Z0-9][a-zA-Z0-9._-]*$/)) {
                        error('Invalid repository name')
                    }

                    if (!params.BLOB_STORE?.trim()) {
                        error('BLOB_STORE cannot be empty')
                    }

                    if (!(params.BLOB_STORE ==~
                        /^[a-zA-Z0-9][a-zA-Z0-9._-]*$/)) {
                        error('Invalid blob store name')
                    }

                    if (params.REPO_FORMAT != 'maven2') {
                        error('This version supports Maven 2 only')
                    }

                    if (!(params.REPO_TYPE in
                        ['proxy', 'hosted', 'group'])) {
                        error('Invalid repository type')
                    }

                    if (params.REPO_TYPE == 'proxy') {

                        if (!params.REMOTE_URL?.trim()) {
                            error('REMOTE_URL is mandatory for Proxy')
                        }

                        if (!(params.REMOTE_URL ==~
                            /^https:\/\/[^\\s]+$/)) {
                            error('Remote URL must use HTTPS')
                        }
                    }

                    if (params.REPO_TYPE == 'group') {

                        if (!params.GROUP_MEMBERS?.trim()) {
                            error('GROUP_MEMBERS required for Group')
                        }
                    }

                    echo 'Parameter validation successful'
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
                            error("Nexus connectivity failed. HTTP ${status}")
                        }

                        echo 'Nexus is reachable'
                    }
                }
            }
        }

        stage('Check Repository and Blob Store') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: env.NEXUS_CREDENTIALS,
                            usernameVariable: 'NEXUS_USER',
                            passwordVariable: 'NEXUS_PASS'
                        )
                    ]) {

                        def repoStatus = sh(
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

                        if (repoStatus != '200') {
                            error("Unable to list repositories: HTTP ${repoStatus}")
                        }

                        def repositories =
                            new JsonSlurperClassic().parseText(
                                readFile('repositories.json')
                            )

                        def existing = repositories.find {
                            it.name == params.REPO_NAME
                        }

                        if (existing) {
                            error(
                                "Repository ${params.REPO_NAME} already exists"
                            )
                        }

                        def blobStatus = sh(
                            script: '''
                                set +x
                                curl -sS \
                                  --connect-timeout 10 \
                                  --max-time 30 \
                                  -u "$NEXUS_USER:$NEXUS_PASS" \
                                  -o blobs.json \
                                  -w "%{http_code}" \
                                  "$NEXUS_URL/service/rest/v1/blobstores"
                            ''',
                            returnStdout: true
                        ).trim()

                        if (blobStatus != '200') {
                            error("Unable to list blob stores: HTTP ${blobStatus}")
                        }

                        def blobStores =
                            new JsonSlurperClassic().parseText(
                                readFile('blobs.json')
                            )

                        def blobExists = blobStores.find {
                            it.name == params.BLOB_STORE
                        }

                        if (!blobExists) {
                            error(
                                "Blob store ${params.BLOB_STORE} does not exist"
                            )
                        }

                        if (params.REPO_TYPE == 'group') {

                            def memberNames = params.GROUP_MEMBERS
                                .split(',')
                                .collect { it.trim() }
                                .findAll { it }

                            if (memberNames.size() !=
                                memberNames.toSet().size()) {
                                error('Duplicate group members are not allowed')
                            }

                            memberNames.each { member ->

                                def found = repositories.find {
                                    it.name == member &&
                                    it.format == 'maven2'
                                }

                                if (!found) {
                                    error(
                                        "Invalid or missing Maven group member: ${member}"
                                    )
                                }

                                if (member == params.REPO_NAME) {
                                    error('A repository cannot include itself')
                                }
                            }

                            env.VALIDATED_GROUP_MEMBERS =
                                memberNames.join(',')
                        }

                        echo 'Repository and blob store validation successful'
                    }
                }
            }
        }

        stage('Production Approval') {
            when {
                expression {
                    return params.REQUIRE_APPROVAL
                }
            }
            steps {
                script {
                    def approval = input(
                        message: """
Approve Nexus repository creation?

Name: ${params.REPO_NAME}
Format: ${params.REPO_FORMAT}
Type: ${params.REPO_TYPE}
Blob Store: ${params.BLOB_STORE}

Remote URL: ${
                            params.REPO_TYPE == 'proxy'
                                ? params.REMOTE_URL
                                : 'Not applicable'
                        }
""",
                        ok: 'Approve Creation'
                    )

                    echo 'Production creation approved'
                }
            }
        }

        stage('Build Repository Configuration') {
            steps {
                script {

                    def payload = [:]

                    payload.online = true

                    payload.storage = [
                        blobStoreName: params.BLOB_STORE,
                        strictContentTypeValidation: true
                    ]

                    payload.maven = [
                        versionPolicy: params.MAVEN_VERSION_POLICY,
                        layoutPolicy: 'STRICT'
                    ]

                    if (params.REPO_TYPE == 'proxy') {

                        payload.proxy = [
                            remoteUrl: params.REMOTE_URL.trim(),
                            contentMaxAge: -1,
                            metadataMaxAge: 1440
                        ]

                        payload.negativeCache = [
                            enabled: true,
                            timeToLive: 1440
                        ]

                        payload.httpClient = [
                            blocked: false,
                            autoBlock: true
                        ]

                        payload.maven.contentDisposition = 'ATTACHMENT'
                    }

                    else if (params.REPO_TYPE == 'hosted') {

                        payload.storage.writePolicy =
                            params.WRITE_POLICY
                    }

                    else if (params.REPO_TYPE == 'group') {

                        payload.group = [
                            memberNames:
                                env.VALIDATED_GROUP_MEMBERS
                                    .split(',')
                                    .toList()
                        ]
                    }

                    writeFile(
                        file: 'repository-payload.json',
                        text: JsonOutput.prettyPrint(
                            JsonOutput.toJson(payload)
                        )
                    )

                    echo 'Repository configuration generated'
                    echo "Repository type: ${params.REPO_TYPE}"
                }
            }
        }

        stage('Create Nexus Repository') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: env.NEXUS_CREDENTIALS,
                            usernameVariable: 'NEXUS_USER',
                            passwordVariable: 'NEXUS_PASS'
                        )
                    ]) {

                        def apiType = params.REPO_TYPE

                        def endpoint =
                            "${env.NEXUS_URL}${env.NEXUS_API}" +
                            "/repositories/maven/${apiType}"

                        def status = sh(
                            script: """
                                set +x

                                curl -sS \
                                  --connect-timeout 10 \
                                  --max-time 60 \
                                  --retry 2 \
                                  --retry-delay 2 \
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
                                : 'No response body'

                            error(
                                "Repository creation failed. HTTP ${status}. " +
                                "Response: ${response.take(2000)}"
                            )
                        }

                        echo 'Nexus repository creation API successful'
                    }
                }
            }
        }

        stage('Verify Repository Creation') {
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
                            error('Unable to verify repository creation')
                        }

                        def repositories =
                            new JsonSlurperClassic().parseText(
                                readFile('verification.json')
                            )

                        def created = repositories.find {
                            it.name == params.REPO_NAME &&
                            it.format == 'maven2' &&
                            it.type == params.REPO_TYPE
                        }

                        if (!created) {
                            error('Repository verification failed')
                        }

                        echo '======================================'
                        echo 'REPOSITORY CREATED SUCCESSFULLY'
                        echo '======================================'
                        echo "Name: ${params.REPO_NAME}"
                        echo "Format: ${params.REPO_FORMAT}"
                        echo "Type: ${params.REPO_TYPE}"
                        echo "URL: ${env.REPOSITORY_URL}"
                        echo '======================================'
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
            echo 'Nexus repository automation failed'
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
