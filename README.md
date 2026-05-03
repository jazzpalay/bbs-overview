# 🧩 作業ログアプリ（Fullstack Overview）

## 📌 概要

作業ログをMarkdown形式で記録・管理できるアプリです。
実務レベルの開発を意識し、特に**非機能要件（セキュリティ・インフラ）**に重点を置いて設計・実装しました。

---

## 🎯 作成目的

* 実務を意識した開発知識の習得
* 非機能要件（特にセキュリティ）の理解
* 学習内容のアウトプットおよび記録

---

## 🏗 アーキテクチャ

```
Client
  ↓
Cloudflare（CDN / WAF）
  ↓
Vercel（Frontend Hosting）
  ↓
Cloudflare
  ↓
EC2（Nginx → Spring Boot）
  ↓
RDS（MySQL）
```

---

## 🔐 インフラ・セキュリティ設計

* Cloudflareを経由したHTTPS通信を強制
* EC2はセキュリティグループによりCloudflare経由のみアクセス許可
* NginxにCloudflare Origin Certificateを設定しSSL終端
* リバースプロキシ構成によりバックエンドアプリケーションを保護

---

## ⚙️ 技術スタック

### Frontend

* Vue 3 / TypeScript / Vite
* Pinia / Axios

### Backend

* Java / Spring Boot
* MyBatis / Flyway

### Infrastructure

* Cloudflare
* Vercel
* AWS（EC2 / RDS / ECR）
* Docker / Nginx

---

## 🔄 CI/CD

* GitHub Actionsを利用
* OIDCを用いたAWSへの安全な認証
* ECRにDockerイメージをプッシュ
* EC2上のコンテナを更新・再起動

---

## ✨ 工夫した点

* フロントエンド・バックエンド・インフラの責務を明確に分離
* JWT + リフレッシュトークンによる認証設計
* CSRFトークンを用いたセキュアなリクエスト制御
* Dockerによるローカル環境の再現性確保
* FlywayによるDBスキーマ管理

---

## 📦 リポジトリ

* Frontend
  https://github.com/jazzpalay/bbs-frontend

* Backend  
  https://github.com/jazzpalay/bbs-backend

---

## 🚀 今後の改善

* テストコードの追加（単体・統合）
* 監視・ログ基盤の導入（CloudWatch等）
* IaC（Terraformなど）によるインフラコード化
* パフォーマンス最適化

---
