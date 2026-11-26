<p align="center"><img src="assets/banner.svg" alt="Bongo: Gay Dating & Chat — Private, safe & nearby — chat, matches and calls (18+)" width="100%"/></p>
<p align="center"><a href="https://play.google.com/store/apps/details?id=com.bongodating.app"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="72"/></a></p>
<p align="center"><img src="https://img.shields.io/badge/status-live_on_Google_Play-22c55e?style=flat-square" alt="status"/> <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android"/> <img src="https://img.shields.io/badge/source-private-555?style=flat-square&logo=github" alt="source private"/> <img src="https://img.shields.io/badge/by-Wushang_Labs-111?style=flat-square" alt="Wushang Labs"/></p>
---

## ✨ Overview

Bongo is a dating and chat app for gay, bi and queer men (18+). It's built privacy-first: rounded locations, disappearing messages, view-once photos, screenshot blocking and full in-app account deletion — with free daily messaging and a **Bongo Pro** subscription for unlimited chat and voice/video calls.

## 🚀 Features

<table>
<tr>
<td width="50%" valign="top"><h3>📍 Nearby discovery</h3>Profiles near you with distance, or explore worldwide</td>
<td width="50%" valign="top"><h3>🎚️ Filters</h3>Age, position and who is online now</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>💞 Mutual likes</h3>Get notified when the interest is mutual</td>
<td width="50%" valign="top"><h3>💬 Real-time chat</h3>Free daily messages; replies always free</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>⏳ Disappearing messages</h3>Messages clear themselves after 24 hours</td>
<td width="50%" valign="top"><h3>👁️ View-once photos</h3>Opened once, then deleted</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>📹 Voice & video calls</h3>In-app calling for Bongo Pro members</td>
<td width="50%" valign="top"><h3>🛡️ Safety & privacy</h3>~1 km rounded location, block/report, screenshot blocking, 29 languages</td>
</tr>
</table>

## 📱 Screenshots

<p align="center">
  <img src="https://play-lh.googleusercontent.com/nNfyiINQUlApFus-Xj9yiooZqyWtwO-XItibBpl_qFZKGgPAwtN_z8tUYc5vfwb-W_3x9etmLXBkfaUBbYf6TQ=w400" width="200" alt="Bongo: Gay Dating & Chat screenshot 1"/>
  <img src="https://play-lh.googleusercontent.com/kx6DTuegtXwErsHDJuWw4BYjh5i2dEY9iEbM_jIA4TG_npcRY9IISqguI2FI_yIAK0OwMR64tUMLgl9LGU3AHw=w400" width="200" alt="Bongo: Gay Dating & Chat screenshot 2"/>
  <img src="https://play-lh.googleusercontent.com/6JGif4fOlpGpecrvn95QuoCFs3jqvtjcBlh-81p-Pzleqlz0eaUkqUKGgkkLcZfTfaMKS-F16cuA4ZHYwi6LKQ=w400" width="200" alt="Bongo: Gay Dating & Chat screenshot 3"/>
  <br/>
  <img src="https://play-lh.googleusercontent.com/ZkI6DeGFko-s8nDrV9H6ZLZH2bWaDUTxQAmFtiIhJbRp7SwBtwi4cJRaUW1dvFfnXr-V0PVPRfL3PQRU6Ws=w400" width="200" alt="Bongo: Gay Dating & Chat screenshot 4"/>
  <img src="https://play-lh.googleusercontent.com/fuxBdU1UDkbMrrQKs-E1FDXQ_romL90vHB-r6RRjo07gGy3ZPCOPO60Kiv4DSg7Du7NE9pVzgEfoy0xNRG8qEw=w400" width="200" alt="Bongo: Gay Dating & Chat screenshot 5"/>
  <img src="https://play-lh.googleusercontent.com/nmdkJZ7zLGadO6-bekLUEgN5nwTQFAion4Mt-o_xcdlrGywig-CQSP704yfpVYuqsq5Gwul4JowsvpfEYLbo=w400" width="200" alt="Bongo: Gay Dating & Chat screenshot 6"/>
</p>

## 🧱 Tech stack

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/Cloud_Firestore-FFA000?style=for-the-badge&logo=firebase&logoColor=black" alt="Cloud Firestore"/>
  <img src="https://img.shields.io/badge/FCM-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="FCM"/>
  <img src="https://img.shields.io/badge/ZegoCloud-0055FF?style=for-the-badge" alt="ZegoCloud"/>
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"/>
  <img src="https://img.shields.io/badge/Google_Play_Billing-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play Billing"/>
</p>

## 🏗️ Architecture

<p align="center"><img src="assets/architecture.svg" alt="Bongo: Gay Dating & Chat architecture diagram" width="100%"/></p>

## 🔍 Engineering highlights

- Detailed **Firestore security rules** so users can only read what they should — chat photos visible only to the two participants
- Privacy by design: only a rounded (~1 km) location is stored; Android screenshots and screen recording are blocked in-app
- Disappearing messages (24h) and view-once photos
- Real-time voice/video calling via ZegoCloud; FCM push with a Supabase-driven notification layer
- Freemium model: free daily message quota + Google Play subscription with free trial
- Localised into **29 languages**; full in-app account and data deletion

## 🔒 About this repository

This is a **product showcase**. The source code, credentials and signing keys are private. Happy to walk through the architecture and code in an interview — reach out below.

---

<p align="center">
  Designed & built by <a href="https://github.com/theajay17"><b>Ajay Kumar Saw</b></a> · Wushang Labs<br/><br/>
  <a href="https://www.linkedin.com/in/ajay-kumar-saw-775aa832a"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:sawajay303@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://play.google.com/store/apps/dev?id=4822433550844528613"><img src="https://img.shields.io/badge/All_apps-Google_Play-34A853?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play"/></a>
</p>
