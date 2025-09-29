# タイマーアプリ / Timer Application

[![Demo](https://img.shields.io/badge/Demo-Live-brightgreen)](https://minato135.github.io/timer-app/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[🇯🇵 日本語](#japanese) | [🇺🇸 English](#english)

---

## Japanese

### 📖 概要

このタイマーアプリは、世界時計、アラーム、ストップウォッチ、タイマーの4つの主要機能を提供する包括的な時間管理ツールです。レスポンシブデザインで、デスクトップとモバイルの両方で快適に使用できます。

### ✨ 主な機能

#### 🌍 世界時計
- **100以上の都市対応**: 世界中の主要都市の時刻を表示
- **インテリジェント検索**: 予測入力による都市検索機能
- **複数の選択方法**: ドロップダウンメニューまたは検索窓から選択
- **リアルタイム更新**: 秒単位で時刻が自動更新
- **時差表示**: 日本時間との時差を分かりやすく表示

#### ⏰ アラーム
- **複数アラーム設定**: 無制限にアラームを追加可能
- **曜日指定**: 特定の曜日のみ作動するアラーム設定
- **スヌーズ機能**: カスタマイズ可能なスヌーズ時間（1-60分）
- **音声通知**: Web Audio APIによる高品質なアラーム音
- **ワンタイムアラーム**: 一度だけ作動するアラーム
- **全角数字対応**: 日本語キーボードに配慮した入力システム
- **Enterキーナビゲーション**: キーボードのみでの操作が可能

#### ⏱️ ストップウォッチ
- **ミリ秒精度**: 0.001秒まで正確な計測
- **スタート/ストップ/リセット**: 基本的な計測機能
- **連続計測**: 一時停止からの再開が可能

#### ⏲️ タイマー
- **カウントダウン機能**: 時間、分、秒を設定してカウントダウン
- **一時停止/再開**: 計測中の一時停止と再開
- **キャンセル機能**: いつでもタイマーをリセット可能
- **視覚的フィードバック**: 残り時間のリアルタイム表示

### 🛠️ 技術仕様

- **フロントエンド**: HTML5, CSS3, Vanilla JavaScript
- **音声**: Web Audio API
- **データ永続化**: localStorage
- **レスポンシブデザイン**: Flexbox レイアウト
- **タイムゾーン**: JavaScript Intl API
- **ブラウザ対応**: モダンブラウザ全般

### 🚀 使用方法

1. **アクセス**: [https://minato135.github.io/timer-app/](https://minato135.github.io/timer-app/) を開く
2. **タブ選択**: 上部のタブから使用したい機能を選択
3. **機能利用**: 各タブの指示に従って機能を使用

#### 世界時計の使い方
1. 「人気都市から選択」ドロップダウンまたは検索窓で都市を選択
2. 「都市を追加」ボタンをクリック
3. 追加された都市の時刻がリアルタイムで表示

#### アラームの使い方
1. 時間と分を入力（全角数字対応）
2. 必要に応じてラベルを入力
3. 曜日を選択（選択しない場合は一度だけ作動）
4. スヌーズ機能の有無を設定
5. 「アラーム追加」ボタンをクリック

### 📱 対応環境

- **OS**: Windows, macOS, Linux, iOS, Android
- **ブラウザ**: Chrome, Firefox, Safari, Edge
- **デバイス**: デスクトップ, タブレット, スマートフォン

### 📄 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

### 🤝 貢献

バグ報告や機能提案は[Issues](https://github.com/minato135/timer-app/issues)で受け付けています。

---

## English

### 📖 Overview

This Timer Application is a comprehensive time management tool that provides four main features: World Clock, Alarm, Stopwatch, and Timer. With responsive design, it works seamlessly on both desktop and mobile devices.

### ✨ Key Features

#### 🌍 World Clock
- **100+ Cities Support**: Display time for major cities worldwide
- **Intelligent Search**: Predictive input search functionality
- **Multiple Selection Methods**: Choose from dropdown menu or search box
- **Real-time Updates**: Automatic time updates every second
- **Time Difference Display**: Clear time difference from Japan time

#### ⏰ Alarm
- **Multiple Alarms**: Add unlimited number of alarms
- **Day Selection**: Set alarms for specific days of the week
- **Snooze Function**: Customizable snooze duration (1-60 minutes)
- **Audio Notifications**: High-quality alarm sounds using Web Audio API
- **One-time Alarms**: Alarms that trigger only once
- **Full-width Number Support**: Japanese keyboard-friendly input system
- **Enter Key Navigation**: Full keyboard-only operation support

#### ⏱️ Stopwatch
- **Millisecond Precision**: Accurate measurement to 0.001 seconds
- **Start/Stop/Reset**: Essential timing controls
- **Continuous Measurement**: Resume from pause functionality

#### ⏲️ Timer
- **Countdown Function**: Set hours, minutes, and seconds for countdown
- **Pause/Resume**: Pause and resume during countdown
- **Cancel Function**: Reset timer at any time
- **Visual Feedback**: Real-time remaining time display

### 🛠️ Technical Specifications

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Audio**: Web Audio API
- **Data Persistence**: localStorage
- **Responsive Design**: Flexbox layout
- **Timezone**: JavaScript Intl API
- **Browser Support**: All modern browsers

### 🚀 How to Use

1. **Access**: Open [https://minato135.github.io/timer-app/](https://minato135.github.io/timer-app/)
2. **Tab Selection**: Choose desired function from top tabs
3. **Use Features**: Follow instructions in each tab

#### World Clock Usage
1. Select city from "Popular Cities" dropdown or search box
2. Click "Add City" button
3. Added city time displays in real-time

#### Alarm Usage
1. Enter hours and minutes (supports full-width numbers)
2. Add label if needed
3. Select days (no selection = one-time alarm)
4. Configure snooze settings
5. Click "Add Alarm" button

### 📱 Supported Environments

- **OS**: Windows, macOS, Linux, iOS, Android
- **Browsers**: Chrome, Firefox, Safari, Edge
- **Devices**: Desktop, Tablet, Smartphone

### 📄 License

This project is released under the MIT License.

### 🤝 Contributing

Bug reports and feature requests are welcome through [Issues](https://github.com/minato135/timer-app/issues).

---

## 🛠️ Development / 開発情報

### Project Structure / プロジェクト構造
```
timer-app/
├── timer.html          # Main application file / メインアプリケーションファイル
├── README.md           # This file / このファイル
└── .git/              # Git repository / Gitリポジトリ
```

### Features Implemented / 実装済み機能
- ✅ World Clock with 100+ cities / 100以上の都市対応世界時計
- ✅ Multi-alarm system with snooze / スヌーズ機能付きマルチアラームシステム
- ✅ Precision stopwatch / 高精度ストップウォッチ
- ✅ Countdown timer / カウントダウンタイマー
- ✅ Responsive design / レスポンシブデザイン
- ✅ Local storage persistence / ローカルストレージによるデータ永続化
- ✅ Full-width number input support / 全角数字入力サポート
- ✅ Keyboard navigation / キーボードナビゲーション

### Technology Stack / 技術スタック
- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **Audio**: Web Audio API for alarm sounds
- **Storage**: localStorage for data persistence
- **Styling**: Custom CSS with Flexbox
- **Icons**: Unicode emoji and text

---

**🤖 Generated with [Claude Code](https://claude.com/claude-code)**

**Co-Authored-By: Claude <noreply@anthropic.com>**