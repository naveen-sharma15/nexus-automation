import groovy.json.JsonOutput

def buildDefaultPayload(String repoName, String repoFormat, String repoType, String blobStore = 'default') {
    def payload = [
        name   : repoName,
        online : true,
        storage: [
            blobStoreName               : blobStore,
            strictContentTypeValidation : true
        ]
    ]

    if (repoType == 'proxy') {
        def defaultRemoteUrls = [
            maven       : 'https://repo1.maven.org/maven2/',
            npm         : 'https://registry.npmjs.org',
            nuget       : 'https://api.nuget.org/v3/index.json',
            docker      : 'https://registry-1.docker.io',
            pypi        : 'https://pypi.org/',
            helm        : 'https://charts.helm.sh/stable',
            go          : 'https://proxy.golang.org',
            rubygems    : 'https://rubygems.org',
            cargo       : 'https://crates.io',
            conan       : 'https://center.conan.io',
            conda       : 'https://repo.anaconda.com/pkgs/main',
            terraform   : 'https://registry.terraform.io',
            huggingface : 'https://huggingface.co'
        ]

        payload.proxy = [
            remoteUrl      : defaultRemoteUrls.get(repoFormat, "https://example.invalid/${repoFormat}"),
            contentMaxAge  : 1440,
            metadataMaxAge : 1440
        ]
        payload.negativeCache = [
            enabled    : true,
            timeToLive : 1440
        ]
        payload.httpClient = [
            blocked   : false,
            autoBlock : true
        ]
    } else if (repoType == 'group') {
        payload.group = [
            memberNames : []
        ]
    }

    switch (repoFormat) {
        case 'maven':
            payload.maven = [
                versionPolicy     : 'RELEASE',
                layoutPolicy      : 'STRICT',
                contentDisposition: 'INLINE'
            ]
            break
        case 'docker':
            payload.docker = [
                v1Enabled      : false,
                forceBasicAuth : true
            ]
            if (repoType == 'hosted') {
                payload.docker.pathEnabled = false
            }
            break
        case 'apt':
            if (repoType == 'hosted') {
                payload.apt = [distribution: 'focal']
            } else if (repoType == 'proxy') {
                payload.apt = [distribution: 'focal', flat: false]
            }
            break
        case 'yum':
            if (repoType == 'hosted') {
                payload.yum = [
                    repodataDepth : 0,
                    deployPolicy  : 'PERMISSIVE'
                ]
            }
            break
        case 'raw':
            if (repoType == 'hosted') {
                payload.raw = [contentDisposition: 'ATTACHMENT']
            }
            break
    }

    return payload
}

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
            description: 'Unique repository name'
        )

        choice(
            name: 'REPO_FORMAT',
            choices: [
                'maven',
                'npm',
                'nuget',
                'docker',
                'pypi',
                'raw',
                'helm',
                'apt',
                'alpine',
                'ansiblegalaxy',
                'cargo',
                'composer',
                'conan',
                'conda',
                'go',
                'oci',
                'pub',
                'r',
                'rubygems',
                'swift',
                'terraform',
                'yum',
                'gitlfs',
                'cocoapods',
                'huggingface',
                'p2'
            ],
            description: 'Select repository format'
        )

        choice(
            name: 'REPO_TYPE',
            choices: ['hosted', 'proxy', 'group'],
            description: 'Select repository type'
        )

        text(
            name: 'REPOSITORY_CONFIG_JSON',
            defaultValue: '',
            description: 'Optional Nexus REST API JSON payload; leave blank to auto-generate a default payload'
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

                    if (!repoName) {
                        error('Repository name is mandatory')
                    }

                    if (!repoName.matches('[a-zA-Z0-9][a-zA-Z0-9._-]*')) {
                        error('Invalid repository name')
                    }

                    def allowedFormats = [
                        'maven', 'npm', 'nuget', 'docker', 'pypi',
                        'raw', 'helm', 'apt', 'alpine',
                        'ansiblegalaxy', 'cargo', 'composer',
                        'conan', 'conda', 'go', 'oci', 'pub',
                        'r', 'rubygems', 'swift', 'terraform',
                        'yum', 'gitlfs', 'cocoapods',
                        'huggingface', 'p2'
                    ]

                    if (!(params.REPO_FORMAT in allowedFormats)) {
                        error('Unsupported repository format')
                    }

                    if (!(params.REPO_TYPE in ['hosted', 'proxy', 'group'])) {
                        error('Invalid repository type')
                    }

                    if (!params.REPOSITORY_CONFIG_JSON?.trim()) {
                        echo 'REPOSITORY_CONFIG_JSON is blank; generating default payload'
                        def defaultMap = buildDefaultPayload(
                            repoName,
                            params.REPO_FORMAT,
                            params.REPO_TYPE,
                            'default'
                        )
                        env.EFFECTIVE_CONFIG_JSON = JsonOutput.prettyPrint(
                            JsonOutput.toJson(defaultMap)
                        )
                    } else {
                        env.EFFECTIVE_CONFIG_JSON = params.REPOSITORY_CONFIG_JSON.trim()
                    }

                    writeFile(file: 'candidate-payload.json', text: env.EFFECTIVE_CONFIG_JSON)

                    def validationExit = sh(
                        script: '''
                            set +x
                            python3 -c '
import json, sys

expected_name = sys.argv[1]
with open("candidate-payload.json", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    sys.stderr.write("Repository configuration must be a JSON object\\n")
    sys.exit(2)

if data.get("name") != expected_name:
    sys.stderr.write("JSON payload name must match REPO_NAME\\n")
    sys.exit(3)

if "online" not in data or data.get("online") is None:
    sys.stderr.write("JSON payload must contain online\\n")
    sys.exit(4)

storage = data.get("storage")
if not isinstance(storage, dict) or not storage.get("blobStoreName"):
    sys.stderr.write("JSON payload must contain storage.blobStoreName\\n")
    sys.exit(5)
' "''' + repoName + '''"
                        ''',
                        returnStatus: true
                    )

                    if (validationExit != 0) {
                        error("Invalid or incomplete repository JSON configuration (exit code ${validationExit})")
                    }

                    env.VALIDATED_PAYLOAD = 'true'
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
with open("candidate-payload.json", encoding="utf-8") as f:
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
""",
                        ok: 'Approve',
                        submitter: 'admin'
                    )
                }
            }
        }

        stage('Generate Configuration') {
            steps {
                script {
                    sh '''
                        set +x
                        python3 -c '
import json
with open("candidate-payload.json", encoding="utf-8") as f:
    data = json.load(f)
with open("repository-payload.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)
    f.write("\\n")
'
                    '''
                    echo 'Repository configuration generated'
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