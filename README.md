# QazaqWordle - Қазақша Wordle 🇰🇿

Complete, production-ready Kazakh Wordle clone with 6,000+ words database.

## ✨ Features

✅ **6,345 Kazakh Words** - Comprehensive word database
✅ **Daily Puzzles** - New word every day based on date
✅ **Special Kazakh Letters** - Full support for Ә Ғ Қ Ң Ө Ұ Ү Һ І on top keyboard row
✅ **Persistent Storage** - Save progress and statistics locally
✅ **Share Results** - Copy emoji grid to clipboard with fallback support
✅ **Statistics Tracking** - Games played, win rate, streaks, guess distribution
✅ **Mobile-First Design** - Optimized for thumb typing
✅ **Help Modal** - Instructions in Kazakh
✅ **Responsive Layout** - Works on all screen sizes
✅ **Physical Keyboard Support** - Works with desktop keyboards too

## 🎮 How to Play

Guess the 5-letter Kazakh word in 6 attempts:
- 🟩 **Green** = Letter in correct position
- 🟨 **Yellow** = Letter in word but wrong position
- ⬛ **Gray** = Letter not in word

## 🚀 Quick Start

### Installation

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

The app will be available at `http://localhost:5173`

## 📁 Project Structure

```
qazaq-wordle/
├── src/
│   ├── components/
│   │   ├── Grid.tsx              # 6x5 game grid
│   │   ├── Keyboard.tsx          # On-screen keyboard (special letters on top)
│   │   ├── Header.tsx            # Top navigation
│   │   ├── StatsModal.tsx        # Statistics display
│   │   ├── HelpModal.tsx         # Game instructions
│   │   └── Toast.tsx             # Notifications
│   ├── lib/
│   │   ├── words.json            # 6,345 Kazakh words
│   │   ├── words.ts              # Word selection logic
│   │   ├── game.ts               # Game logic
│   │   └── storage.ts            # localStorage management
│   ├── utils/
│   │   └── share-utils.ts        # Share functionality
│   ├── App.tsx                   # Main application
│   ├── main.tsx                  # Entry point
│   ├── index.css                 # Global styles
│   └── vite-env.d.ts            # TypeScript declarations
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── postcss.config.js
```

## 🎨 Keyboard Layout

```
Row 1 (TOP): Ә Ғ Қ Ң Ө Ұ Ү Һ І     ← Special Kazakh letters
Row 2:       Й Ц У К Е Н Г Ш Щ З Х Ъ
Row 3:       Ф Ы В А П Р О Л Д Ж Э
Row 4:       [ENTER] Я Ч С М Т Ь Б Ю Ё [⌫]
```

## 💾 Data Storage

All data is stored locally in browser:
- `wordle-kz-game-{dayIndex}` - Game state per day
- `wordle-kz-stats` - Overall statistics

## 🔧 Technical Details

### Word Database
- **6,345 words** from the uploaded JSON file
- All words are 5 letters long
- Includes special Kazakh Cyrillic characters
- Words are in lowercase in JSON, converted to uppercase for gameplay

### Daily Puzzle System
```typescript
// Day 0 = January 1, 2024
const dayIndex = Math.floor((now - startDate) / (24 * 60 * 60 * 1000));
const word = WORD_LIST[dayIndex % WORD_LIST.length];
```

### Letter Evaluation Algorithm
1. **Pass 1**: Mark all correct position matches (green)
2. **Pass 2**: Mark present letters from remaining (yellow)
3. Properly handles duplicate letters

### Share Format
```
QazaqWordle #42 3/6

🟩⬛⬛⬛🟩
⬛🟨🟩⬛⬛
🟩🟩🟩🟩🟩
```

## 🌐 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari 13+ (iOS & macOS)
- ✅ Mobile browsers (Android 8+)

## 📱 Mobile Optimizations

- Touch targets ≥44px (iOS/Android standards)
- Viewport locked (no zoom)
- Safe area support (iPhone notch)
- Touch-optimized keyboard
- Smooth animations

## 🎯 Features Breakdown

### Game Logic (`src/lib/game.ts`)
- Day index calculation
- Guess evaluation with duplicate letter handling
- Keyboard state management

### Storage (`src/lib/storage.ts`)
- Type-safe localStorage operations
- Per-day game persistence
- Statistics tracking
- Data validation
- Migration support

### Share (`src/utils/share-utils.ts`)
- Emoji grid generation
- Modern Clipboard API
- Legacy fallback (execCommand)
- Native Share API (mobile)
- Data validation

### Components
- **Grid**: Animated game board with color feedback
- **Keyboard**: Kazakh layout with special letters on top
- **Modals**: Stats and help with clean UI
- **Toast**: Non-intrusive notifications

## 🔨 Customization

### Change Start Date
```typescript
// src/lib/game.ts
export const START_DATE = new Date(2024, 0, 1); // Your date
```

### Add More Words
Add to `src/lib/words.json`:
```json
[
  "қазақ",
  "сөзім",
  "your-word-here"
]
```

### Modify Colors
```typescript
// src/components/Grid.tsx
case 'correct': return 'bg-emerald-600';  // Your color
case 'present': return 'bg-amber-500';
case 'absent': return 'bg-slate-700';
```

## 📊 Statistics

The app tracks:
- Games played
- Win percentage
- Current streak
- Maximum streak
- Guess distribution (1-6)

## 🧪 Testing

### Test the Build
```bash
npm run build
npm run preview
```

### Test Features
- ✅ Daily word selection
- ✅ Word validation
- ✅ Letter evaluation
- ✅ Storage persistence
- ✅ Share functionality
- ✅ Statistics tracking
- ✅ Keyboard input (touch & physical)
- ✅ Modal interactions

## 🚢 Deployment

### Build
```bash
npm run build
# Output in dist/ folder
```

### Deploy to
- **Vercel**: `vercel deploy`
- **Netlify**: Drag & drop `dist/` folder
- **GitHub Pages**: Push `dist/` to gh-pages branch
- **Any static host**: Upload `dist/` folder

### Environment Variables
None required - all configuration is in code.

## 📝 License

MIT License - Free to use and modify.

## 🙏 Credits

- Word database provided by user
- Based on the original Wordle by Josh Wardle
- Built with React, TypeScript, and Tailwind CSS

## 🐛 Known Issues

None currently. Report issues via GitHub.

## 🔮 Future Enhancements

Possible additions:
- [ ] Dark/light theme toggle
- [ ] Hard mode (must use revealed hints)
- [ ] Colorblind mode
- [ ] Word definitions (Kazakh dictionary integration)
- [ ] Archive mode (play previous days)
- [ ] Leaderboards
- [ ] Sound effects
- [ ] PWA support (offline play)

## 📞 Support

For issues or questions, check:
1. This README
2. Code comments
3. Component documentation

---

**Қазақ тілінде ойнайық! 🇰🇿**

Made with ❤️ for Kazakh language learners and enthusiasts.
