<div align="center">

# 🔐 AI Video Vault

**Cada vídeo generado con IA, con su receta.**

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_+_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

### [▶ Ver la web](https://ai-vault-six.vercel.app/) · acceso privado

<img width="100%" alt="Pantalla de acceso de AI Video Vault" src="https://github.com/user-attachments/assets/3bc524c3-5324-468a-b362-aa1d53c65cc4" />

</div>

Galería privada, desarrollada entre dos amigos, para saber con qué modelo, parámetros y hardware salió cada vídeo, y compararlos.

## ✨ Qué incluye

| Función | Detalle |
| --- | --- |
| 🧬 **Metadatos** | Prompt, modelo, pasos, seed, LoRAs, VAE y cuantización de vídeos de Wan2GP, Maestro y ComfyUI |
| 📥 **Importación por lotes** | Por URL, incluidos datasets de Hugging Face |
| ⚖️ **Comparador 1 vs 1** | Reproducción sincronizada y diferencias entre los ajustes de cada vídeo |
| 📈 **Analíticas** | Modelos más usados y eficiencia normalizada (s/step/MP) |
| 🖥️ **Perfil de hardware** | GPU, VRAM y RAM con historial de ampliaciones |
| 🎬 **Modo cine** | Pantalla completa, ficha técnica flotante y atajos de teclado |

## 🧱 Stack

React 19 · TypeScript · Vite · Tailwind CSS · Firebase (Auth, Firestore) · mediainfo.js · Recharts

## Arranque en local

```bash
git clone https://github.com/JuanmaWL/AI-Vault.git
cd AI-Vault
npm install
npm run dev
```

Crea un archivo `.env` con la configuración de tu proyecto de Firebase: `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID` y `VITE_FIREBASE_APP_ID`.

Los usuarios se crean desde la consola de Firebase.
