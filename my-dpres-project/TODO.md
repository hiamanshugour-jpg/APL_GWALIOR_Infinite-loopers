# Smart Voice SOS Fix - TODO

## Status: 🚀 In Progress

### [ ] 1. Install Speech Recognition Plugin
- `npm install @capacitor-community/speech-recognition`
- `npm install @capacitor-community/speech-recognition-android` (Android specific)

### [ ] 2. Update capacitor.config.json
- Add speech recognition plugin config

### [ ] 3. Add Android Permissions
- Update `android/app/src/main/AndroidManifest.xml`
- Add `<uses-permission android:name="android.permission.RECORD_AUDIO" />`

### [ ] 4. Rewrite voice-sos.js
- Replace Web Speech API with Capacitor plugin
- Add Hindi (`hi-IN`) + English keyword matching
- Continuous listening mode
- Better error handling + permissions request
- Web fallback for desktop browsers

### [x] 5. Sync Capacitor  
- Manual: `npx @capacitor/cli copy android && npx @capacitor/cli update android`

### [ ] 6. Test on Android
- Build: `npx cap build android` 
- Install APK on device
- Check mic permission popup
- Test Hindi/English: "पुलिस", "एम्बुलेंस", "आग", "police", "ambulance", "fire"
- Verify location detection + auto-dial

### [x] 7. Browser Testing (Web Fallback)
- ✅ Web Speech API fallback included

**Current Step: 1/7 - Installing plugin**
