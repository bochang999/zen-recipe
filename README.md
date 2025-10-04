# 🧘 Zen Recipe

**Native Android Recipe Management App**

A complete rewrite of [petit-recipe](https://github.com/bochang999/petit-recipe) from Capacitor PWA to native Android, focusing on performance, reliability, and enhanced user experience.

## 📱 Overview

Zen Recipe is a modern, intuitive recipe management application built with native Android technologies. It provides a seamless offline-first experience for organizing, searching, and scaling your favorite recipes.

## ✨ Features

### 🔄 Migrated Features (from petit-recipe)
- **Recipe Management**: Full CRUD operations (Create, Read, Update, Delete)
- **Search Functionality**: Search recipes by name or ingredients
- **Portion Scaling**: Adjust ingredients for 1-4 servings
- **Offline Support**: Complete offline functionality
- **Data Management**: JSON import/export capabilities
- **Sorting Options**: Sort by date, name, or favorites

### 🚀 Enhanced Features (Native Android)
- **📸 Image Support**: Recipe photos with camera integration
- **🎤 Voice Input**: Speech-to-text for recipe creation
- **⏰ Cooking Timers**: Built-in notification timers
- **📤 Share Recipes**: Share recipes with other apps
- **☁️ Cloud Backup**: Automatic data backup
- **🔍 Advanced Search**: Fast, intelligent search engine

## 🏗️ Architecture

### Technology Stack
- **Language**: Kotlin
- **Architecture**: MVVM + Repository Pattern
- **Database**: Room (SQLite)
- **UI Framework**: Material Design 3
- **Navigation**: Navigation Component
- **Minimum SDK**: API 24 (Android 7.0)
- **Target SDK**: API 34 (Android 14)

### Project Structure
```
app/
├── src/main/java/com/zenrecipe/app/
│   ├── data/           # Room entities, DAOs, database
│   ├── repository/     # Data repository implementations
│   ├── viewmodel/      # ViewModels for UI state management
│   ├── ui/            # Fragments and UI components
│   │   ├── recipes/   # Recipe list screen
│   │   ├── detail/    # Recipe detail screen
│   │   ├── add/       # Add recipe screen
│   │   ├── edit/      # Edit recipe screen
│   │   ├── favorites/ # Favorites screen
│   │   └── settings/  # Settings screen
│   └── utils/         # Utility classes and helpers
└── src/main/res/
    ├── layout/        # XML layout files
    ├── values/        # Colors, strings, themes
    ├── drawable/      # Icons and graphics
    ├── navigation/    # Navigation graphs
    └── menu/          # Menu resources
```

## 🎨 Design System

### Color Palette (Zen Theme)
- **Primary**: `#4A6741` (Zen Green)
- **Secondary**: `#8D6E63` (Warm Brown)
- **Accent**: `#FFC107` (Golden Yellow)
- **Background**: `#FAFAFA` (Light Gray)

### Material Design 3
- Modern, accessible UI components
- Dynamic color theming support
- Consistent design language
- Responsive layouts for all screen sizes

## 🗃️ Data Migration

### From petit-recipe JSON Format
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

### To Room Database
- **Recipe Entity**: Core recipe information
- **Ingredient Entity**: Recipe ingredients with relationships
- **Instruction Entity**: Step-by-step cooking instructions
- **Automatic Migration**: Built-in JSON import utility

## 🚀 Getting Started

### Prerequisites
- Android Studio Hedgehog | 2023.1.1+
- JDK 17+
- Android SDK API 24+
- Kotlin 1.9.20+

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/bochang999/zen-recipe.git
   cd zen-recipe
   ```

2. Open in Android Studio:
   - Launch Android Studio
   - Open the project directory
   - Wait for Gradle sync

3. Build and run:
   ```bash
   ./gradlew assembleDebug
   ./gradlew installDebug
   ```

### Import Existing Data
1. Export your data from petit-recipe as JSON
2. Use the import feature in Settings
3. All recipes will be automatically converted

## 📋 Development Roadmap

### ✅ Milestone 1: Data Layer & Architecture
- [x] Project setup and configuration
- [x] Room database design
- [x] Repository pattern implementation
- [x] ViewModel integration
- [x] JSON migration utility

### 🔄 Milestone 2: UI Layer
- [ ] Recipe list screen
- [ ] Recipe detail screen
- [ ] Add/Edit recipe screen
- [ ] Favorites screen
- [ ] Settings screen

### 📋 Milestone 3: Enhanced Features
- [ ] Image support with camera
- [ ] Voice input functionality
- [ ] Cooking timer notifications
- [ ] Share functionality
- [ ] Cloud backup integration

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Development Guidelines
- Follow Kotlin coding conventions
- Write meaningful commit messages
- Add tests for new features
- Update documentation

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Related Projects

- **Original App**: [petit-recipe](https://github.com/bochang999/petit-recipe) (Capacitor PWA)
- **Project Management**: [Linear Project](https://linear.app/bochang-labo/project/zen-recipe-936f974b5deb)

## 📞 Support

For issues and feature requests, please use the [Issues](https://github.com/bochang999/zen-recipe/issues) tab.

---

🧘 **Zen Recipe** - Find peace in cooking, one recipe at a time.

**Built with ❤️ using Android Studio Claude Integration**