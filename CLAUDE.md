# CLAUDE.md — spring-petclinic

このファイルは Claude Code がこのリポジトリで作業するときの前提・指示をまとめたもの。
（通常は `/init` で自動生成できるが、本ファイルはガイダンス用の事前版・保険）

## プロジェクト概要
- **Spring PetClinic**：動物病院の受付を題材にした Spring Boot のサンプルアプリ。
- 飼い主（Owner）・ペット（Pet）・通院（Visit）・獣医（Vet）を管理する Web アプリ。

## 技術スタック
- 言語 / 実行環境：**Java 17 以上**
- フレームワーク：**Spring Boot**（Spring MVC / Spring Data JPA / Bean Validation）
- テンプレート：**Thymeleaf**（サーバサイドレンダリング）
- ビルド：**Maven**（`./mvnw` ラッパー）
- DB：デフォルトは **H2（インメモリ）**。起動時に schema / data を投入。MySQL / PostgreSQL はプロファイルで切替。

## よく使うコマンド
- 起動：`./mvnw spring-boot:run` → http://localhost:8080/
- テスト：`./mvnw test`
- ビルド：`./mvnw package`（成果物は `target/*.jar`）
- H2 コンソール：http://localhost:8080/h2-console

## ディレクトリ構成（主要）
- `src/main/java/org/springframework/samples/petclinic/`
  - `owner/` … Owner / Pet / Visit と各 Controller・Repository（飼い主まわりの中心）
  - `vet/` … 獣医
  - `system/` … 共通設定・エラー処理
  - `model/` … 共通の基底クラス
- `src/main/resources/`
  - `templates/` … Thymeleaf テンプレート（例：`owners/ownerDetails.html`, `owners/createOrUpdateOwnerForm.html`）
  - `db/h2/` … `schema.sql` / `data.sql`（H2 用の初期化スクリプト）
  - `messages/` … メッセージ（i18n）
- `src/test/java/...` … テスト

## ドメインモデル（今回の作業に関係する箇所）
- `Owner`：飼い主。氏名・住所・電話など。Pet を複数持つ。
- `Pet` / `Visit`：ペットと通院記録。
- 今回の「通院メモ（備考）」は **Owner 単位** で持たせる想定（詳細は要件定義書を参照）。

## 規約・注意
- 変更は**最小限**。既存の流れ・既存テストを壊さない。まず動く最小限から。
- DB は H2 インメモリ。スキーマに関わる変更は `db/h2/schema.sql` と JPA エンティティの整合に注意。
- 変更後は必ず `./mvnw test` を通す。画面確認は `./mvnw spring-boot:run`。
- コミット・プッシュ・破壊的コマンドは**人の確認**を取る（`.claude/settings.json` 参照）。

## 現在の作業
- 受付向けに、各 **Owner に「通院メモ（備考）」を残せる**ようにする改修。
- 要件・未決事項はナレッジの要件定義書（`通院メモ機能_要件定義書`）に従う。
