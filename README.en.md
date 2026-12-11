<div align="center">

<img src="mabuu-logo.webp" width="160" alt="Mabuu">

# Mabuu Care

### Augmentative and alternative communication for everyday life

**Washington Campos** · Co-founder, Product & Engineering<br>
**Status** · Android closed beta. iOS (iPhone and iPad) in development. Family Dashboard in operation.

[Português](README.md) · [Official website](https://mabuucare.com.br) · [Family Dashboard](https://painel.mabuucare.com.br)

</div>

## In brief

**Mabuu Care** develops assistive technology for augmentative and alternative communication (AAC). Its mobile app, **Mabuu Fala**, lets people use picture cards and assemble spoken messages on their devices, including offline. Families can personalize the communication board and, with consent for usage statistics, follow activity through the **Family Dashboard**.

## My role

I'm **Washington Campos, the co-founder responsible for product and engineering**. My work spans product conception, architecture, full-stack development and the platform roadmap.

- **Product and validation.** I define how people use communication boards and visual routines, how families personalize the experience, and which features enter the closed beta or need further validation.
- **Architecture and delivery.** I work across the Flutter app, the Next.js Family Dashboard, and the Fastify and PostgreSQL services behind profiles, synchronization and usage reporting.
- **Technical decisions and strategy.** I lead decisions on offline access, on-device processing, consent and relationship-based permissions, and use those decisions to guide the roadmap for professional and institutional workflows.

## Product validation

- **33 families participated in the Mabuu Fala Android closed beta.** This is a participation count.
- **Incubated at Tiradentes Innovation Center**, as recorded in Mabuu Care's institutional materials.

## Product screenshots

![Mabuu Fala communication board on an iPad with illustrated cards and a phrase bar](capturas/prancha.webp)

The screenshots show the actual app and dashboard in demo environments with fictional profiles and data. Some screens include features in development.

| Experience | Demo |
|---|---|
| Communication board | [Board](capturas/prancha.webp) · [Building a message](capturas/frase.webp) · [Short GIF](capturas/mabuu-fala.gif) |
| Visual routines | [Activity schedule](capturas/rotinas.webp) |
| Family support | [Family Dashboard](capturas/painel-da-familia.webp) · [Companion mode](capturas/acompanhante.webp) |

## Who it's for

Mabuu Fala is designed for children and adults who need communication support, including some autistic and other neurodivergent people. An illustrated board can help a person ask for a break, make a choice, or take part in a conversation. Visual routines help them see what comes next. [ASHA overview of AAC](https://www.asha.org/njc/aac/)

AAC can also support people with cerebral palsy, stroke or traumatic brain injury, ALS, or multiple sclerosis when speech or access to communication is affected. The appropriate way to use the board depends on each person's needs and abilities. [ASHA clinical overview](https://www.asha.org/Practice-Portal/Professional-Issues/Augmentative-and-Alternative-Communication/) · [MS Society on communication aids](https://www.mssociety.org.uk/about-ms/signs-and-symptoms/speech/managing-speech-problems)

## Features and delivery status

> ✅ In operation · 🧪 Closed beta · 🔬 Prototype · 🛠️ In development or awaiting release · 🗺️ Planned

| Feature | Experience | Status |
|---|---|---|
| **Communication board** | Illustrated cards, quick requests, phrase building and on-device speech in Portuguese, English and Spanish. | 🧪 Android · 🛠️ New board and Home/School modes |
| **Visual routines** | An illustrated schedule shows the current activity and what's next. | 🛠️ Schedule implemented, with phone and tablet refinements underway |
| **Eye-gaze access** | The camera estimates which part of the board the user is looking at. The user confirms a selection with a double blink, dwell or prolonged eye closure. | 🔬 Prototype for Android, iPhone and iPad, already used by participants on physical devices |
| **Caregiver area and companion mode** | Caregivers personalize the board or follow activity from a companion device. | 🧪 Android |
| **Family Dashboard** | View activity, manage profiles and manage the account. | ✅ In operation · 🛠️ Updated overview implemented |
| **Professional and school workflows** | Manage caseloads and view relevant activity. Families authorize relationships and can receive guidance. | 🛠️ Initial app and API workflows awaiting release · 🗺️ Dedicated dashboards |
| **Clinics and public-sector networks** | Institution-scoped roles, reporting and sponsored access. | 🗺️ Planned |
| **Mabuu team** | Provides support and administers accounts. | ✅ Account administration in operation |

Essential communication works offline on both Free and Premium plans. Premium extends personalization and reporting. Institutional licensing is planned. [Official website](https://mabuucare.com.br)

## Architecture

```text
┌────────────────────────────────────────────────────────┐
│                   Presentation layer                   │
│    Flutter app · Next.js dashboard · Public website    │
├────────────────────────────────────────────────────────┤
│                    Application layer                   │
│       On-device speech · Synchronization · Sessions    │
├────────────────────────────────────────────────────────┤
│               Data and integration layer               │
│    SQLite/Drift · PostgreSQL · MediaPipe (prototype)    │
├────────────────────────────────────────────────────────┤
│                       Domain layer                     │
│      Cards · Phrases · Routines · Profiles and links   │
└────────────────────────────────────────────────────────┘
```

The mobile app separates UI, domain rules and data access by feature. The device loads cards, assembles messages and speaks them locally. With consent, usage events enter a persistent local queue for later synchronization. The Fastify API checks sessions and profile access before returning aggregate activity to the Family Dashboard. PostgreSQL stores server-side data.

See the [public engineering notes (Portuguese)](docs/engenharia.md) for two sequence diagrams, architecture decision records and a fictional OpenAPI contract example.

## Applied AI and computer vision

| Area | Approach | Status |
|---|---|---|
| **Eye-gaze access** | MediaPipe processes camera frames on-device to help select cards when touching the screen is difficult. | 🔬 In use by participants on physical devices |
| **Familiar Voice (Voz do Aconchego)** | Generate card audio from an authorized voice sample, with offline playback in the proposed design. | ✅ ElevenLabs integration enabled |
| **Progress summaries** | Draft a summary from authorized activity and session records for a professional to review before sharing. | 🗺️ Planned |

## Privacy and security

- Usage statistics require profile-level consent. The reporting flow carries interaction events and keeps phrase text, photos and camera frames out of that stream.
- The eye-gaze prototype processes camera frames on the device.
- The app protects its caregiver area with a PIN. The app and dashboard use separate sessions, with access scoped to the authorized profile and purpose.
- The Family Dashboard provides account export and deletion. The public website also offers an account deletion flow.

## Roadmap

- Refine the communication board, visual routines and eye-gaze access based on use on physical devices.
- Release the initial professional workflows and extend them to a dedicated dashboard.
- Develop organization-scoped roles, permissions and sponsored access for institutional pilots.
- Improve synchronization for cards and communication boards across devices.
- Improve Familiar Voice and validate AI-assisted progress summaries with human review.

## About this repository

This public repository presents Mabuu Care, Mabuu Fala and selected engineering decisions. The production implementation is kept in a private repository.

*Updated December 11, 2026.*
