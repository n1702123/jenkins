# Jenkins Pipeline 操作手冊

## 目錄
1. [環境準備](#環境準備)
2. [基礎概念](#基礎概念)
3. [建立第一個 Pipeline](#建立第一個-pipeline)
4. [Pipeline 語法詳解](#pipeline-語法詳解)
5. [實踐範例](#實踐範例)
6. [常見問題](#常見問題)

---

## 環境準備

### 使用 Docker 運行 Jenkins

```bash
docker run -d --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

```bash
docker start jenkins
```

### 查看初始密碼
```bash
docker logs jenkins | grep -A 5 "Please use the following password"
```

### 訪問 Jenkins
- 打開瀏覽器：http://localhost:8080
- 輸入初始密碼完成首次登入

### 常用 Docker 命令
| 命令 | 說明 |
|------|------|
| `docker logs jenkins` | 查看 Jenkins 日誌 |
| `docker stop jenkins` | 停止容器 |
| `docker start jenkins` | 重新啟動 |
| `docker rm jenkins` | 刪除容器 |
| `docker exec -it jenkins bash` | 進入容器終端 |

---

## 基礎概念

### 什麼是 Pipeline？

Pipeline 是 Jenkins 中定義 CI/CD 工作流程的方式。它將構建、測試、部署等步驟組織成一個有序的流程。

### Pipeline 的兩種形式

#### 1. Declarative Pipeline（聲明式）
- **特點**：簡單易讀，結構清晰
- **適用**：大多數常見場景
- **推薦**：初學者

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
    }
}
```

#### 2. Scripted Pipeline（指令式）
- **特點**：靈活強大，可編寫複雜邏輯
- **適用**：複雜的條件判斷和動態流程
- **難度**：進階

```groovy
node {
    stage('Build') {
        echo 'Building...'
    }
}
```

### 核心概念

| 概念 | 說明 |
|------|------|
| **Agent** | 執行 Pipeline 的節點（any = 任何可用節點） |
| **Stage** | Pipeline 的階段（如：Build、Test、Deploy） |
| **Step** | Stage 中的具體執行步驟 |
| **Post** | Pipeline 完成後的後置操作（成功/失敗） |

---

## 建立第一個 Pipeline

### 步驟 1：建立新 Job

1. 進入 Jenkins 首頁
2. 點擊左側「**New Item**」
3. 輸入 Job 名稱：`my-first-pipeline`
4. 選擇「**Pipeline**」
5. 點擊「**OK**」

### 步驟 2：配置 Pipeline

1. 向下滾動找到「**Pipeline**」部分
2. 在「**Definition**」下拉選單選擇「**Pipeline script**」
3. 在「**Script**」文字框中複製以下程式碼：

```groovy
pipeline {
    agent any
    
    stages {
        stage('Hello') {
            steps {
                echo '========== Stage 1: Hello =========='
                echo 'Hello from Jenkins Pipeline!'
            }
        }
        
        stage('Build') {
            steps {
                echo '========== Stage 2: Build =========='
                echo 'Building the project...'
                sleep(time: 2, unit: 'SECONDS')
                echo 'Build completed!'
            }
        }
        
        stage('Test') {
            steps {
                echo '========== Stage 3: Test =========='
                echo 'Running tests...'
                sleep(time: 2, unit: 'SECONDS')
                echo 'Tests passed!'
            }
        }
    }
    
    post {
        success {
            echo '✓ Pipeline executed successfully!'
        }
        failure {
            echo '✗ Pipeline failed!'
        }
    }
}
```

### 步驟 3：保存並執行

1. 點擊「**Save**」保存設定
2. 點擊「**Build Now**」開始執行
3. 在左側「**Build History**」中點擊剛剛的構建項目
4. 點擊「**Console Output**」查看執行日誌

### 預期輸出

```
========== Stage 1: Hello ==========
Hello from Jenkins Pipeline!
========== Stage 2: Build ==========
Building the project...
Build completed!
========== Stage 3: Test ==========
Running tests...
Tests passed!
✓ Pipeline executed successfully!
```

---

## Pipeline 語法詳解

### 基本結構

```groovy
pipeline {
    agent any                    // 指定執行節點
    
    environment {               // 定義環境變數
        BUILD_VERSION = "1.0.0"
    }
    
    stages {                    // 定義執行階段
        stage('Stage Name') {
            steps {             // 執行步驟
                echo 'Hello'
            }
        }
    }
    
    post {                      // 後置操作
        always {
            echo 'Cleanup'
        }
    }
}
```

### 常用指令

#### 1. echo - 輸出文字
```groovy
echo 'This is a message'
```

#### 2. sh - 執行 Shell 命令（Linux/Mac）
```groovy
sh 'ls -la'
sh './build.sh'
```

#### 3. bat - 執行 Windows 命令
```groovy
bat 'dir'
bat 'build.bat'
```

#### 4. sleep - 延遲執行
```groovy
sleep(time: 5, unit: 'SECONDS')
```

#### 5. error - 拋出錯誤中止執行
```groovy
if (condition) {
    error('Build failed!')
}
```

#### 6. 環境變數
```groovy
environment {
    PROJECT_NAME = "my-app"
    VERSION = "1.0.0"
}

// 使用環境變數
echo "Project: ${PROJECT_NAME}"
echo "Current Build: ${env.BUILD_NUMBER}"
```

### 條件執行

```groovy
stage('Deploy') {
    when {
        branch 'main'           // 僅在 main 分支執行
    }
    steps {
        echo 'Deploying...'
    }
}
```

### 並行執行

```groovy
stage('Tests') {
    parallel {
        stage('Unit Tests') {
            steps {
                echo 'Running unit tests...'
            }
        }
        stage('Integration Tests') {
            steps {
                echo 'Running integration tests...'
            }
        }
    }
}
```

### 超時設置

```groovy
stage('Build') {
    options {
        timeout(time: 10, unit: 'MINUTES')
    }
    steps {
        echo 'Building...'
    }
}
```

---

## 實踐範例

### 範例 1：完整的 CI/CD Pipeline

```groovy
pipeline {
    agent any
    
    environment {
        APP_NAME = "my-application"
        VERSION = "1.0.0"
        BUILD_DIR = "build"
    }
    
    stages {
        stage('準備') {
            steps {
                echo "========== 準備階段 =========="
                echo "應用程式：${APP_NAME}"
                echo "版本：${VERSION}"
                echo "構建編號：${env.BUILD_NUMBER}"
            }
        }
        
        stage('檢查代碼') {
            steps {
                echo "========== 代碼檢查 =========="
                echo "正在檢查代碼質量..."
                sh 'echo "Code quality check passed"'
            }
        }
        
        stage('構建') {
            steps {
                echo "========== 構建階段 =========="
                sh 'mkdir -p ${BUILD_DIR}'
                sh 'echo "Build output" > ${BUILD_DIR}/output.txt'
                echo "構建完成！"
            }
        }
        
        stage('單元測試') {
            steps {
                echo "========== 單元測試 =========="
                sh 'echo "Running unit tests..."'
                sh 'sleep 2'
                echo "✓ 所有單元測試通過"
            }
        }
        
        stage('整合測試') {
            steps {
                echo "========== 整合測試 =========="
                sh 'echo "Running integration tests..."'
                sh 'sleep 2'
                echo "✓ 所有整合測試通過"
            }
        }
        
        stage('部署到測試環境') {
            steps {
                echo "========== 部署到測試環境 =========="
                echo "部署 ${APP_NAME} v${VERSION} 到測試環境..."
                sh 'sleep 1'
                echo "✓ 部署成功"
            }
        }
        
        stage('部署到生產環境') {
            when {
                branch 'main'
            }
            steps {
                echo "========== 部署到生產環境 =========="
                echo "部署 ${APP_NAME} v${VERSION} 到生產環境..."
                sh 'sleep 1'
                echo "✓ 生產環境部署成功"
            }
        }
    }
    
    post {
        always {
            echo "========== 清理工作 =========="
            echo "正在清理臨時文件..."
        }
        
        success {
            echo "✓✓✓ Pipeline 執行成功 ✓✓✓"
        }
        
        failure {
            echo "✗✗✗ Pipeline 執行失敗 ✗✗✗"
        }
    }
}
```

### 範例 2：並行測試 Pipeline

```groovy
pipeline {
    agent any
    
    stages {
        stage('構建') {
            steps {
                echo 'Building application...'
                sh 'echo "Build completed"'
            }
        }
        
        stage('並行測試') {
            parallel {
                stage('單元測試') {
                    steps {
                        echo 'Running unit tests...'
                        sh 'sleep 3'
                        echo '✓ Unit tests passed'
                    }
                }
                
                stage('集成測試') {
                    steps {
                        echo 'Running integration tests...'
                        sh 'sleep 3'
                        echo '✓ Integration tests passed'
                    }
                }
                
                stage('代碼檢查') {
                    steps {
                        echo 'Running code analysis...'
                        sh 'sleep 3'
                        echo '✓ Code analysis passed'
                    }
                }
            }
        }
        
        stage('部署') {
            steps {
                echo 'Deploying application...'
                echo '✓ Deployment successful'
            }
        }
    }
}
```

### 範例 3：帶條件和錯誤處理的 Pipeline

```groovy
pipeline {
    agent any
    
    options {
        timeout(time: 1, unit: 'HOURS')
        timestamps()
    }
    
    stages {
        stage('構建') {
            steps {
                echo '[構建] 開始編譯代碼...'
                sh 'echo "Compilation successful"'
            }
        }
        
        stage('測試') {
            steps {
                echo '[測試] 執行測試...'
                sh 'echo "Tests passed"'
            }
        }
        
        stage('部署到開發環境') {
            steps {
                echo '[部署] 部署到開發環境...'
                sh 'echo "Deploy to dev"'
            }
        }
        
        stage('部署到生產環境') {
            when {
                branch 'main'
            }
            steps {
                echo '[部署] 部署到生產環境...'
                sh 'echo "Deploy to production"'
            }
        }
    }
    
    post {
        always {
            echo '[清理] Pipeline 執行完成'
        }
        
        success {
            echo '[成功] ✓ 所有階段執行成功'
        }
        
        failure {
            echo '[失敗] ✗ 構建失敗，請檢查日誌'
        }
        
        unstable {
            echo '[警告] ⚠ Pipeline 存在警告'
        }
    }
}
```

---

## 常見問題

### Q1: Pipeline 執行失敗怎麼辦？

**A:** 檢查 Console Output（控制台輸出）：
1. 點擊構建項目
2. 點擊「Console Output」
3. 查看錯誤訊息
4. 根據錯誤修復 Pipeline

### Q2: 如何使用真實的 Git 倉庫？

**A:** 在 Pipeline 中添加 `checkout` 步驟：

```groovy
stages {
    stage('Checkout') {
        steps {
            git 'https://github.com/your-username/your-repo.git'
        }
    }
}
```

### Q3: 環境變數的優先級？

**A:** 高到低順序：
1. Jenkins 全域設定
2. Job 級環境變數
3. Pipeline 環境變數
4. 系統環境變數

### Q4: 如何在多個節點上並行執行？

**A:** 使用 `parallel` 語法：

```groovy
parallel {
    stage('Node 1') {
        agent { label 'node1' }
        steps { ... }
    }
    stage('Node 2') {
        agent { label 'node2' }
        steps { ... }
    }
}
```

### Q5: 如何設置構建超時？

**A:** 使用 `timeout` 選項：

```groovy
options {
    timeout(time: 30, unit: 'MINUTES')
}
```

### Q6: Pipeline 與傳統 Freestyle Job 的區別？

| 特性 | Pipeline | Freestyle Job |
|------|----------|---------------|
| 代碼版本管理 | ✓ 支援 | ✗ 不支援 |
| 複雜流程 | ✓ 支援 | ✗ 有限 |
| 並行執行 | ✓ 支援 | ✗ 不支援 |
| 學習曲線 | ⚠ 陡峭 | ✓ 平緩 |

---

## 進階主題

### 從 Git 倉庫讀取 Jenkinsfile

1. 在專案根目錄建立 `Jenkinsfile`：

```groovy
// Jenkinsfile
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building from Git repository'
            }
        }
    }
}
```

2. 在 Jenkins Job 中：
   - 進入 Pipeline 設定
   - Definition 選擇「Pipeline script from SCM」
   - 選擇 Git
   - 輸入倉庫 URL
   - 點擊 Save

### 使用參數化構建

```groovy
pipeline {
    agent any
    
    parameters {
        string(name: 'VERSION', defaultValue: '1.0.0', description: '版本號')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'test', 'prod'], description: '部署環境')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: '跳過測試')
    }
    
    stages {
        stage('Deploy') {
            steps {
                echo "部署版本: ${params.VERSION}"
                echo "環境: ${params.ENVIRONMENT}"
                if (!params.SKIP_TESTS) {
                    echo "執行測試..."
                }
            }
        }
    }
}
```

---

## 總結

本手冊涵蓋了 Jenkins Pipeline 的基礎知識和實踐應用：

- ✓ 環境準備和初始設置
- ✓ 基本概念和 Pipeline 形式
- ✓ 建立和配置 Pipeline
- ✓ 常用語法和指令
- ✓ 多個實踐範例
- ✓ 常見問題解答

**建議學習步驟：**
1. 完成「建立第一個 Pipeline」部分
2. 嘗試「範例 1：完整的 CI/CD Pipeline」
3. 將 Pipeline 應用到真實項目
4. 根據需要使用進階主題

祝學習愉快！🚀
