// ============================================================
// API Tests — порт вашего GitHub Actions workflow на Jenkins
//
// Триггеры (задача типа Multibranch Pipeline):
//   - PR из develop в main  (CHANGE_TARGET == 'main')  → lint + тесты + Allure
//   - пуш в develop                                     → lint + тесты + Allure
//   - пуш/слияние в main                                → lint + тесты + Allure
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

    options {
        // Защита от параллельных сборок: общий docker compose
        // (имя проекта и порты 8000/8001) иначе поедет.
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
    }

    environment {
        // Уникальное имя compose-проекта на сборку — страховка на будущее,
        // если решите снять disableConcurrentBuilds().
        COMPOSE_PROJECT_NAME = "ci-${env.BRANCH_NAME ?: 'pr'}-${env.BUILD_NUMBER}"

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
        // Запускается внутри временного Docker-контейнера с Python,
        // поэтому НЕ зависит от наличия python3 на агенте Jenkins.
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
                    branch 'develop'
                    branch 'main'
                }
            }
            stages {
                stage('Run Ruff') {
                    steps {
                        // ВАЖНО (dind-схема): демон живёт в контейнере jenkins_docker,
                        // поэтому -v "$WORKSPACE:/app" НЕ доезжает — путь существует
                        // только в контейнере jenkins, и демон монтировал бы пустоту.
                        // Код передаём тар-пайпом через stdin (как это делает
                        // docker build с контекстом) — работает с удалённым демоном.
                        // Версия ruff зафиксирована (как в requirements);
                        // pip-кэш в named volume демона — та же версия = wheel из кэша.
                        // Код возврата != 0 → стадия падает, PR останется красным.
                        // catchError: линт НЕ обрывает пайплайн — тесты и Allure
                        // отработают, но сборка всё равно будет красной.
                        catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                            sh '''
                                tar cf - --exclude=.git . | \
                                docker run -i --rm \
                                  -v ruff-pip-cache:/root/.cache/pip \
                                  python:3.11-slim \
                                  sh -c "mkdir -p /app && tar xf - -C /app && pip install --quiet ruff==0.17.4 && cd /app && ruff check ."
                            '''
                        }
                        // Раскомментировать, если используете ruff format:
                        // sh '''
                        //     tar cf - --exclude=.git . | \
                        //     docker run -i --rm \
                        //       -v ruff-pip-cache:/root/.cache/pip \
                        //       python:3.11-slim \
                        //       sh -c "mkdir -p /app && tar xf - -C /app && pip install --quiet ruff==0.17.4 && cd /app && ruff format --check ."
                        // '''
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
                    branch 'develop'
                    branch 'main'
                }
            }
            stages {

                stage('Create .env') {
                    steps {
                        // Аналог блока "Create .env file" из GitHub Actions:
                        // не-секреты берём из environment, пароль — из credentials
                        withCredentials([string(credentialsId: 'postgres-password',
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
                        // --wait блокируется до готовности контейнеров и падает
                        // по таймауту, если что-то не поднялось.
                        // ВАЖНО: требует healthcheck'ов в docker-compose.yml.
                        sh 'docker compose up -d --build --wait --wait-timeout 120'
                        sh 'docker compose ps'
                    }
                }

                stage('Build test image') {
                    steps {
                        sh 'docker build -t api-tests -f Dockerfile .'
                    }
                }

                stage('Run API tests') {
                    steps {
                        // dind: bind-том с результатами не доедет до демона,
                        // поэтому контейнер без --rm, а результаты забираем
                        // через docker cp (клиент тянет их из демона в workspace).
                        // catchError: при падении тестов пайплайн НЕ обрывается,
                        // чтобы отработала стадия Allure Report, но сборка
                        // всё равно останется красной (buildResult: FAILURE).
                        catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                            sh '''
                                docker rm -f api-tests-run >/dev/null 2>&1 || true
                                set +e
                                docker run --name api-tests-run --network host api-tests
                                code=$?
                                set -e
                                mkdir -p allure-results
                                docker cp api-tests-run:/app/allure_results/. allure-results/ || true
                                docker rm api-tests-run >/dev/null || true
                                exit $code
                            '''
                        }
                    }
                }
            }
        }

        // ============================================================
        // Стадия 3: Allure-отчёт
        // Аналог job'а allure-report; в Jenkins отчёт проще делать
        // плагином Allure — он сам рисует вкладку Allure в сборке.
        // Требуется установленный plugin "Allure".
        // when тот же, что у тестов: на пропущенных сборках
        // allure-results не существует и плагин упал бы.
        // ============================================================
        stage('Allure Report') {
            when {
                anyOf {
                    allOf {
                        expression { env.CHANGE_ID != null }
                        expression { env.CHANGE_TARGET == 'main' }
                    }
                    branch 'develop'
                    branch 'main'
                }
            }
            steps {
                // Отчёт собирается ВСЕГДА, когда есть allure-results
                // (тесты могли упасть — catchError выше это допускает).
                // Если результатов нет вообще (сервисы не поднялись),
                // аккуратно пропускаем, чтобы не ронять сборку второй раз.
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    script {
                        if (fileExists('allure-results')) {
                            allure([
                                includeProperties: false,
                                jdk: '',
                                properties: [],
                                reportBuildPolicy: 'ALWAYS',
                                results: [[path: 'allure-results']]
                            ])
                        } else {
                            echo '⚠️ allure-results не найдены — отчёт не собран (сервисы не поднялись или тесты не запускались)'
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            // Гасим контейнеры и чистим рабочую папку (аналог "Stop containers")
            sh 'docker compose down -v --remove-orphans || true'
            cleanWs()
        }
        success {
            echo '✅ Сборка завершена успешно'
        }
        failure {
            echo '❌ Пайплайн упал — PR не может быть смержен (красный статус)'
        }
    }
}