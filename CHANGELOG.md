# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v2.0.0] - 2025-08-04

### Added
- 🎯 Multi-timeframe functionality using request.security()
- ⚙️ Timeframe selection input parameter
- 📊 Info table showing selected timeframe
- 📈 Zero line reference for better orientation
- 🎨 Enhanced visual styling and transparency
- 📚 Comprehensive documentation structure
- 🧪 Testing framework setup
- 🤖 GitHub Actions workflow for validation

### Changed
- ⬆️ Upgraded from Pine Script v4 to v5
- 🏗️ Restructured code into modular functions
- 🎨 Updated color scheme with improved transparency
- 📝 Enhanced code comments and documentation
- 🏷️ Updated function names to v5 syntax (ta.rsi, ta.ema)

### Fixed
- 🐛 Resolved compatibility issues with Pine Script v5
- 🔧 Fixed transparency syntax for modern Pine Script
- �� Improved histogram and line plot rendering

### Technical Details
- Split calculations into separate functions for multi-timeframe support
- Implemented proper historical value access for color logic
- Enhanced T3 moving average implementation
- Added comprehensive error handling

## [v1.0.0] - Original Release

### Added
- ✨ Original B-Xtrender indicator by @Puppytherapy
- 📊 Short-term and long-term oscillators
- 🎯 T3 smoothed signal line
- 🔄 Reversal signal detection
- 🎨 Color-coded histogram and line plots
- ⚙️ Customizable input parameters

### Features
- RSI-based momentum oscillator
- EMA difference calculation for short-term signals
- Single EMA RSI for long-term trend
- T3 moving average smoothing
- Visual reversal markers
- Dual histogram display (oscillator and trend)
