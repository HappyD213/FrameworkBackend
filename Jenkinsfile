// ============================================================
// API Tests — порт вашего GitHub Actions workflow на Jenkins
//
// Триггеры (задача типа Multibranch Pipeline):
//   - PR из develop в main  (CHANGE_TARGET == 'main')  → lint + тесты
//   - пуш в develop                                     → lint + тесты
//   - слияние в main                                    → lint + тесты + Allure-отчёт
//
// Секреты (Manage Jenkins → Credentials):
//   - "postgres-password"  (Secret Text) — только POSTGRES_PASSWORD.
//
// НЕ-секреты лежат прямо в environment ниже (аналог vars в GitHub Actions):
//   POSTGRES_USER, POSTGRES_DB_AUTH, POSTGRES_DB_UNIVERSITY, URL сервисов.
// .env собирается из двух источников: environment + credentials.
// ============================================================

pipeline {
    agent any

    environment {
        // ID secret-text credential с паролем БД
        ENV_CREDENTIALS_ID = 'postgres-password'

        // ---- НЕ-секреты (бывшие vars в GitHub Actions) ----
        // POSTGRES_PASSWORD тут НЕ кладем — он в credentials 'postgres-password'
        POSTGRES_USER                   = 'postgres'
        POSTGRES_DB_AUTH                = 'auth'
        POSTGRES_DB_UNIVERSITY          = 'university'
        UNIVERSITY_SERVICE_INTERNAL_URL = 'http://university:8000'
        UNIVERSITY_SERVICE_API_URL      = 'http://127.0.0.1:8001'
        AUTH_SERVICE_INTERNAL_URL       = 'http://auth:8000'
        AUTH_SERVICE_API_URL            = 'http://127.0.0.1:8000'
    }

    stages {

        // ============================================================
        // Стадия 1: линтинг (ruff)
        // Запускается на PR в main и на ветках develop / main
        // ============================================================
        stage('Lint (ruff)') {
            when {
                anyOf {
                    // PR с целью main:
                    allOf {
                        expression { env.CHANGE_ID != null }
                        expression { env.CHANGE_TARGET == 'main' }
                    }
                    // Ветки develop и main:
                    anyOf {
                        branch 'develop'
                        branch 'main'
                    }
                }
            }
            stages {
                stage('Setup Python') {
                    steps {
                        // Вариант с системным python3; при необходимости —
                        // tool 'python' из Global Tool Configuration:
                        sh 'python3 --version'
                    }
                }
                stage('Install Ruff') {
                    steps {
                        sh 'python3 -m pip install --user ruff'
                    }
                }
                stage('Run Ruff') {
                    steps {
                        // Код возврата != 0 → стадия падает, PR останется красным
                        sh 'python3 -m ruff check .'
                        // Раскомментировать, если используете ruff format:
                        // sh 'python3 -m ruff format --check .'
                    }
                }
            }
        }

        // ============================================================
        // Стадия 2: API-тесты в docker compose
        // (аналог job'а test из вашего workflow)
        // ============================================================
        stage('API Tests') {
            when {
                anyOf {
                    allOf {
                        expression { env.CHANGE_ID != null }
                        expression { env.CHANGE_TARGET == 'main' }
                    }
                    anyOf {
                        branch 'develop'
                        branch 'main'
                    }
                }
            }
            stages {

                stage('Create .env') {
                    steps {
                        // Аналог блока "Create .env file" из GitHub Actions:
                        // не-секреты берём из environment, пароль — из credentials
                        withCredentials([string(credentialsId: env.ENV_CREDENTIALS_ID,
                                        variable: 'POSTGRES_PASSWORD')]) {
                            sh '''
                                {
                                  echo "POSTGRES_PASSWORD=${POSTGRES_PASSWORD}"
                                  echo "POSTGRES_USER=${POSTGRES_USER}"
                                  echo "POSTGRES_DB_AUTH=${POSTGRES_DB_AUTH}"
                                  echo "POSTGRES_DB_UNIVERSITY=${POSTGRES_DB_UNIVERSITY}"
                                  echo "UNIVERSITY_SERVICE_INTERNAL_URL=${UNIVERSITY_SERVICE_INTERNAL_URL}"
                                  echo "UNIVERSITY_SERVICE_API_URL=${UNIVERSITY_SERVICE_API_URL}"
                                  echo "AUTH_SERVICE_INTERNAL_URL=${AUTH_SERVICE_INTERNAL_URL}"
                                  echo "AUTH_SERVICE_API_URL=${AUTH_SERVICE_API_URL}"
                                } > .env
                                chmod 600 .env
                            '''
                        }
                    }
                }

                stage('Build and start services') {
                    steps {
                        sh 'docker compose up -d --build'
                        // Ждём, пока сервисы поднимутся:
                        sh 'sleep 10 && docker compose ps'
                    }
                }

                stage('Build test image') {
                    steps {
                        sh 'docker build -t api-tests -f Dockerfile .'
                    }
                }

                stage('Run API tests') {
                    steps {
                        sh '''
                            mkdir -p allure-results
                            docker run --rm \
                              --network host \
                              -v "$WORKSPACE/allure-results:/app/allure_results" \
                              api-tests
                        '''
                    }
                }
            }
        }

        // ============================================================
        // Стадия 3: Allure-отчёт
        // Аналог job'а allure-report; в Jenkins отчёт проще делать
        // плагином Allure — он сам рисует вкладку Allure в сборке.
        // Требуется установленный plugin "Allure Commandline".
        // ============================================================
        stage('Allure Report') {
            // В Actions отчёт генерился только на push в develop;
            // здесь — на всех прогонах (можно сузить, как у вас)
            steps {
                // Запуск тестов уже положил результаты в allure-results/
                // Плагин Allure соберёт отчёт и покажет его в UI сборки:
                allure([
                    includeProperties: false,
                    jdk: '',
                    properties: [],
                    reportBuildPolicy: 'ALWAYS',
                    results: [[path: 'allure-results']]
                ])
            }
        }
    }

    post {
        always {
            // Гасим контейнеры и чистим рабочую папку (аналог "Stop containers")
            sh 'docker compose down -v || true'
            cleanWs()
        }
        success {
            echo '✅ Линт и API-тесты прошли'
        }
        failure {
            echo '❌ Пайплайн упал — PR не может быть смержен (красный статус)'
        }
    }
}
