# Quick Setup Guide - QazaqWordle

## 🚀 Get Started in 3 Steps

### Step 1: Install Dependencies
```bash
cd kazakh-wordle-complete
npm install
```

### Step 2: Run Development Server
```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

### Step 3: Build for Production
```bash
npm run build
```

The built files will be in the `dist/` folder, ready to deploy.

---

## 📦 What's Included

✅ **Complete Wordle Game**
- 6,345 Kazakh words from your JSON database
- Daily puzzle system (changes every day)
- All game features working

✅ **All Components Compiled**
- Grid with color feedback
- Kazakh keyboard (special letters on top row)
- Statistics tracking
- Share functionality
- Help modal in Kazakh

✅ **Production Ready**
- TypeScript strict mode
- Tailwind CSS for styling
- Vite for fast builds
- All optimizations applied

---

## 🎮 Features

### Keyboard Layout
```
Row 1: Ә Ғ Қ Ң Ө Ұ Ү Һ І  ← Special Kazakh letters (NO highlighting)
Row 2: Й Ц У К Е Н Г Ш Щ З Х Ъ
Row 3: Ф Ы В А П Р О Л Д Ж Э
Row 4: [ENTER] Я Ч С М Т Ь Б Ю Ё [⌫]
```

### Storage
- Game state saved per day
- Statistics: wins, streaks, distribution
- All data in localStorage

### Share
- Emoji grid: 🟩🟨⬛
- Format: `QazaqWordle #DAY X/6`
- Clipboard API with legacy fallback

---

## 🔧 Key Files

| File | Purpose |
|------|---------|
| `src/App.tsx` | Main game logic |
| `src/lib/words.json` | 6,345 word database |
| `src/lib/words.ts` | Word selection |
| `src/lib/game.ts` | Game mechanics |
| `src/lib/storage.ts` | Data persistence |
| `src/components/Keyboard.tsx` | Kazakh keyboard |
| `src/components/Grid.tsx` | Game board |
| `src/utils/share-utils.ts` | Share functionality |

---

## 🌐 Deploy

### Option 1: Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Option 2: Netlify
1. Build: `npm run build`
2. Drag `dist/` folder to netlify.com

### Option 3: Any Static Host
1. Build: `npm run build`
2. Upload `dist/` folder to your host

---

## ✅ Verify Everything Works

After running `npm run dev`, test:
- [ ] Grid displays (6x5 cells)
- [ ] Keyboard shows (special letters on top)
- [ ] Can type letters
- [ ] Can submit guess with ENTER
- [ ] Word validation works
- [ ] Colors show correctly (green/yellow/gray)
- [ ] Stats button opens modal
- [ ] Help button shows instructions
- [ ] Share button copies to clipboard
- [ ] Game saves progress
- [ ] Physical keyboard works

---

## 🐛 Troubleshooting

### Issue: `npm install` fails
**Solution**: Make sure you have Node.js 18+ installed
```bash
node --version  # Should be 18.0.0 or higher
```

### Issue: Port 5173 in use
**Solution**: Vite will automatically try next port (5174, 5175, etc.)

### Issue: Words not loading
**Solution**: Check `src/lib/words.json` exists with 6,345 words

### Issue: TypeScript errors
**Solution**: Run `npm install` again to ensure all dependencies are installed

---

## 📝 Notes

- **Start Date**: January 1, 2024 (Day 0)
- **Word Selection**: Cycles through all 6,345 words
- **Today's Day**: Calculated from start date
- **Storage Prefix**: `wordle-kz-`
- **Keyboard**: Special Kazakh letters on TOP row (not highlighted)

---

## 🎯 Next Steps

1. Run `npm run dev` to see it in action
2. Test all features
3. Customize colors/text if needed
4. Build and deploy!

**That's it! You have a fully functional Kazakh Wordle! 🇰🇿**
