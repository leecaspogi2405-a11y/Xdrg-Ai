# Xdrg AI — Complete starter project

Includes a responsive HTML interface, OpenAI-backed chat and image endpoints, browser speech recognition/text-to-speech controls, an Android WebView wrapper, and a GitHub Actions APK workflow.

## Important security note
The OpenAI secret key must **never** be embedded in `public/index.html`, `public/config.js`, or the APK. The browser calls `/api/chat` and `/api/images`; the backend reads `OPENAI_API_KEY` from its private environment. The key pasted into a chat should be revoked and replaced before use.

## 1. Deploy the backend
Deploy the `backend/` directory as a Node 20 web service (or Docker service). Set private environment variables in the hosting provider:
- `OPENAI_API_KEY` = your newly created key
- `OPENAI_CHAT_MODEL` = `gpt-4.1-mini` (or a model available to your account)
- `OPENAI_IMAGE_MODEL` = `gpt-image-1` (requires image model access/billing)

The service listens on `0.0.0.0` and `PORT`. Check `https://YOUR-HOST/api/health` after deployment. This starter has basic request validation but does not yet include user authentication, per-user quotas, or abuse protection; add those before making it widely public.

## 2. Connect the HTML
Edit `public/config.js` and set `window.XDRG_API_BASE` to the deployed HTTPS backend URL. Copy the updated `public/index.html` and `public/config.js` to `android/app/src/main/assets/` before building. The checked-in Android assets are a matching copy of the starter UI and use the same placeholder until configured.

## 3. Build the APK on GitHub
Upload the contents of this project to a GitHub repository, commit to `main`, then open **Actions → Build Xdrg AI APK → Run workflow**. Download the `Xdrg-AI-APK` artifact. This workflow has been provided but not executed from this environment, so an APK build is not claimed as tested here.

## 4. Voice
Voice uses browser/device speech recognition and speech synthesis. Availability depends on the Android WebView/browser and installed speech services; it is not a separate server voice-generation endpoint.
