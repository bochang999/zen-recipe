# Zen Recipe - Android Studio Claude Integration

## プロジェクト概要

**Zen Recipe** は、既存のpetit-recipeアプリ（Capacitor PWA）をネイティブAndroidアプリとして完全に作り直したレシピ管理アプリです。

### 🎯 プロジェクト目標
- Capacitorアプリの不具合問題解決
- ネイティブAndroidパフォーマンス向上
- 既存機能の完全移植
- Android特有機能の追加

## 元アプリケーション情報

### 📱 petit-recipe (Capacitor版)
- **Repository**: https://github.com/bochang999/petit-recipe
- **Linear Project**: https://linear.app/bochang-labo/project/petit-recipe-3212309e057e/overview
- **Technology**: Capacitor.js + PWA
- **Status**: 不具合多発により作り直し決定

### 🔧 主要機能
1. **レシピ管理**: CRUD操作 (作成・読み込み・更新・削除)
2. **検索機能**: 名前・材料での検索
3. **分量調整**: 1-4人分でのスケーリング
4. **オフライン対応**: 完全オフライン機能
5. **データ管理**: JSON形式でのエクスポート/インポート

## Zen Recipe (ネイティブ版) 仕様

### 🏗️ 技術スタック
- **Language**: Kotlin
- **Architecture**: MVVM + Repository Pattern
- **Database**: Room (SQLite)
- **UI Framework**: Material Design 3
- **Navigation**: Navigation Component
- **Minimum SDK**: API 24 (Android 7.0)
- **Target SDK**: API 34 (Android 14)

### 📦 依存関係
```gradle
// Core Android
implementation 'androidx.core:core-ktx:1.12.0'
implementation 'androidx.appcompat:appcompat:1.6.1'
implementation 'com.google.android.material:material:1.11.0'

// Architecture Components
implementation "androidx.lifecycle:lifecycle-viewmodel-ktx:$lifecycle_version"
implementation "androidx.lifecycle:lifecycle-livedata-ktx:$lifecycle_version"

// Room Database
implementation "androidx.room:room-runtime:$room_version"
implementation "androidx.room:room-ktx:$room_version"
ksp "androidx.room:room-compiler:$room_version"

// Navigation
implementation "androidx.navigation:navigation-fragment-ktx:$nav_version"
implementation "androidx.navigation:navigation-ui-ktx:$nav_version"
```

### 🎨 デザインシステム
- **Primary Color**: #4A6741 (禅的な緑)
- **Secondary Color**: #8D6E63 (温かみのある茶)
- **Accent Color**: #FFC107 (アクセント黄)
- **Theme**: Material Design 3 ベース

## データ移行計画

### 📋 既存データ構造
```json
{
  "id": "string",
  "name": "string", 
  "servings": "integer",
  "cookTime": "string",
  "ingredients": [
    {
      "name": "string",
      "amount": "number", 
      "unit": "string"
    }
  ],
  "steps": ["string array"]
}
```

### 🗃️ 新データベース構造 (Room)
```kotlin
@Entity(tableName = "recipes")
data class Recipe(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val name: String,
    val servings: Int,
    val cookTime: String,
    val isFavorite: Boolean = false,
    val createdAt: Long = System.currentTimeMillis(),
    val updatedAt: Long = System.currentTimeMillis()
)

@Entity(tableName = "ingredients")
data class Ingredient(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val recipeId: Long,
    val name: String,
    val amount: Double,
    val unit: String,
    val order: Int
)

@Entity(tableName = "instructions")
data class Instruction(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val recipeId: Long,
    val step: String,
    val order: Int
)
```

### 🔄 移行ツール
- JSON Import/Export utility
- 既存レシピデータの自動変換
- バッチインポート機能

## 実装フェーズ

### Phase 1: 基盤構築 ✅
- [x] プロジェクト作成
- [x] 基本アーキテクチャ設計
- [x] Material Design 3 テーマ
- [x] Navigation Component セットアップ

### Phase 2: データレイヤー (進行中)
- [ ] Room データベース設計
- [ ] Repository パターン実装
- [ ] ViewModel 作成
- [ ] JSON移行ツール

### Phase 3: UIレイヤー
- [ ] レシピリスト画面
- [ ] レシピ詳細画面
- [ ] レシピ追加・編集画面
- [ ] 設定画面

### Phase 4: 拡張機能
- [ ] 画像サポート
- [ ] 音声入力
- [ ] タイマー機能
- [ ] 共有機能

## Development Workflow

### 🔧 開発コマンド
```bash
# プロジェクトビルド
./gradlew build

# デバッグAPK作成
./gradlew assembleDebug

# テスト実行
./gradlew test

# リリースAPK作成
./gradlew assembleRelease
```

### 📋 Linearワークフロー
- Issue作成: `linear-issue "機能名" "説明"`
- 進捗更新: `linear-comment "issue_id" "作業内容"`
- ステータス変更: `linear-status "issue_id" "Done"`

## Linear Integration

### 🔗 プロジェクト情報
- **Team**: BOC (Bochang's labo)
- **Project**: petit-recipe → Zen Recipe
- **Workflow**: ai assistant knowledge hub

### 📝 Progress Tracking
このプロジェクトの進捗は Linearで管理されます：
- フェーズ別のマイルストーン
- 機能別Issue管理
- 日次進捗レポート

## Support

### 🛠️ 開発環境
- Android Studio Hedgehog | 2023.1.1+
- Kotlin 1.9.20+
- Gradle 8.1.4+
- JDK 17+

### 📚 参考資料
- [Material Design 3](https://m3.material.io/)
- [Android Architecture Guide](https://developer.android.com/guide/architecture)
- [Room Database](https://developer.android.com/training/data-storage/room)
- [Navigation Component](https://developer.android.com/guide/navigation)

---

🧘 **Zen Recipe** - 心穏やかな料理体験を提供するAndroidアプリ

🤖 Generated with Claude Code - Android Studio Integration