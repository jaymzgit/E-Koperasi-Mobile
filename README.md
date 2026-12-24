<h1 align="center">E-Koperasi PSP</h1>

<p align="center">
  <b>Point your camera at a product. Get the price.</b><br />
  A shopping app for the student co-op at Politeknik Seberang Perai.
</p>

<p align="center">
  <img alt="platform: Android 9+" src="https://img.shields.io/badge/platform-Android%209+-3ddc84?style=flat-square&logo=android&logoColor=white" />
  <img alt="Java: 8" src="https://img.shields.io/badge/Java-8-b07219?style=flat-square" />
  <img alt="TensorFlow Lite: on-device" src="https://img.shields.io/badge/TensorFlow%20Lite-on--device-ff6f00?style=flat-square&logo=tensorflow&logoColor=white" />
  <img alt="Firebase: backend" src="https://img.shields.io/badge/Firebase-backend-dd2c00?style=flat-square&logo=firebase&logoColor=white" />
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#credits">Credits</a>
</p>

e-Koperasi lets staff and students browse the co-op, scan products and order from their phones. It was a diploma final year project and won a **Gold Award at iDRIVE 2024, UTHM**.

## Features

|  | Feature |  |
| :--: | :-- | :-- |
| 📷 | **Product scanning** | Recognises a product through the camera and shows its price in RM. |
| 🛍️ | **Catalogue** | Food, drinks, stationery and miscellaneous items. |
| 🛒 | **Cart and payment** | Pay by cash or online. Stock goes down after an online payment is approved. |
| 🧾 | **Order history** | Past orders with their items, total and payment method. |
| 📢 | **Announcements** | News from the co-op. |
| 🔑 | **Accounts** | Register, log in, and reset a password with a code sent by SMS. |

## How it works

```mermaid
flowchart LR
    Camera[Camera frame] --> Model[TensorFlow Lite model] --> Name[Product name]
    Name --> DB[(Firebase Realtime Database)] --> Price[Price on screen]
```

The model was trained with Google's Teachable Machine and runs on the phone. Results under 60% confidence are ignored.

<details>
<summary><b>The 7 products it recognises</b></summary>
<br />

Softlan 1L, Mi Sedaap Korean, TamTam, KitKat, Tinge, Chips More! Mini, Julies Oat

</details>

**Built with** Java, Android SDK 33, CameraX, TensorFlow Lite and Firebase.

## Getting started

You need [Android Studio](https://developer.android.com/studio) and a [Firebase](https://firebase.google.com/) project.

1. Get the code and open it in Android Studio

   ```bash
   git clone https://github.com/jaymzgit/E-Koperasi-Mobile.git
   ```

2. In Firebase, turn on Realtime Database and phone sign-in. Replace `app/google-services.json` with your own.
3. Sync Gradle and run the app on a phone with Android 9 or newer. Scanning needs a real camera.

Online payment opens a separate web page that is not in this repository. To use it, set your own page address in `Payment.java`.

## Credits

Built by [jaymzgit](https://github.com/jaymzgit), [Gurmit147](https://github.com/Gurmit147) and [NaqibKhusairy](https://github.com/NaqibKhusairy).
