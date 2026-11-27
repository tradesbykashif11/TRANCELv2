# Firebase setup (simple Hindi)

1. console.firebase.google.com par jaakar **Add project** dabaye. Naam: `trancel`. Analytics band rakhein.
2. Project ke andar **Android icon** dabaye. Package name: `com.trancel.trancel_customer`. Baaki skip karein.
3. **Build > Authentication > Get started > Sign-in method**: **Email/Password** aur **Google** dono Enable karein.
4. **Build > Firestore Database > Create database**: location `asia-south1 (Mumbai)`, **Production mode**. Phir **Rules** tab me `firestore.rules` file ka text paste karke **Publish** karein.
5. **Project settings (gear icon) > Your apps** me `google-services.json` download karein. Is file ke 4 values chahiye:
   - `current_key` = apiKey
   - `mobilesdk_app_id` = appId
   - `project_number` = messagingSenderId
   - `project_id` = projectId
6. Authentication > Google provider ke andar **Web SDK configuration > Web client ID** copy karein.
7. Ye values `lib/firebase_config.dart` me daalni hain (ya mujhe bhej dein, main bhar dunga).

Note: Email login iske bad chalega. Google login ke liye ek fixed signing key (SHA-1) bhi chahiye, wo baad me mai set karunga.
