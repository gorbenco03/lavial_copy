<div align="center">

# 🚄 Lavial

### Aplicație modernă de cumpărare bilete pentru transport

**O experiență premium de cumpărare bilete, cu design luxos, animații fluide și funcționalități avansate**

[![React Native](https://img.shields.io/badge/React%20Native-0.79.6-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-53.0-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Stripe](https://img.shields.io/badge/Stripe-0.45-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)

[![License](https://img.shields.io/badge/license-Proprietary-red?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20Android-lightgrey?style=flat-square)](https://github.com)

</div>

---

## 📋 Cuprins

- [Despre](#-despre)
- [Caracteristici](#-caracteristici)
- [Screenshots](#-screenshots)
- [Arhitectură](#-arhitectură)
- [Tech Stack](#-tech-stack)
- [Instalare](#-instalare)
- [Configurare](#-configurare)
- [Utilizare](#-utilizare)
- [Build pentru Production](#-build-pentru-production)
- [Securitate](#-securitate)
- [Contribuții](#-contribuții)
- [Licență](#-licență)

---

## 🎯 Despre

**Lavial** este o aplicație mobilă modernă dezvoltată cu React Native și Expo, care oferă utilizatorilor o experiență premium de cumpărare bilete pentru transport. Aplicația combină un design elegant cu funcționalități avansate, inclusiv integrare Stripe pentru plăți securizate, generare QR codes, export PDF și multe altele.

### Puncte Cheie

- ✅ **Design Modern**: Interfață elegantă cu gradient-uri premium și animații fluide
- ✅ **Plăți Securizate**: Integrare completă Stripe pentru procesare plăți
- ✅ **Offline First**: Bilete salvate local, accesibile fără internet
- ✅ **Multi-Currency**: Suport pentru multiple valute (RON, EUR, etc.)
- ✅ **Student Discount**: Sistem de discount pentru studenți
- ✅ **QR Code**: Generare automată QR codes pentru validare
- ✅ **Export PDF**: Export bilete în format PDF sau imagine

---

## ✨ Caracteristici

### 🎯 Funcționalități Principale

#### 🔍 Căutare Rută Avansată
- Selectare din listă completă de orașe disponibile
- Validare automată pentru destinații (doar rute valide)
- Istoric recent pentru selecții rapide
- Buton swap pentru inversarea rapidă a rutelor
- Validare date (nu permite selectarea datelor trecute)
- Calendar interactiv cu zile disponibile marcate

#### 📅 Detalii Cursă
- Informații complete despre călătorie
- Prețuri transparente (toate taxele incluse)
- Suport multi-currency (RON, EUR, etc.)
- Ora plecare și sosire
- Stații de plecare și sosire
- Animații moderne și fluide
- Design card elegant cu gradient-uri

#### 👤 Date Pasager
- Formular intuitiv pentru date personale
- Validare în timp real pentru toate câmpurile
- Design modern și accesibil
- Keyboard avoiding views
- Auto-completare și sugestii

#### 💳 Checkout & Plată
- Integrare completă Stripe Payment Sheet
- Plăți securizate cu card (Visa, Mastercard, etc.)
- Suport Apple Pay (iOS) și Google Pay (Android)
- Discount pentru studenți (25% cu ID student)
- Rezumat comanda detaliat cu breakdown preț
- Suport pentru promo codes
- Validare în timp real

#### 🎫 Gestionare Bilete
- Salvare offline automată în AsyncStorage
- QR code generat automat pentru fiecare bilet
- Export PDF profesional sau imagine
- Acces rapid la "Biletele Mele"
- Ștergere individuală sau în masă
- Filtrare și căutare bilete
- Detalii complete pentru fiecare bilet

### 🎨 Design & UX

#### Design Luxos & Modern
- Gradient-uri premium și sofisticate
- Animații fluide și responsive (60fps)
- Paletă de culori modernă și consistentă
- Tipografie Clash Grotesk (6 variante)
- Shadow-uri și efecte de blur elegante
- Card-uri cu rounded corners și elevation

#### Experiență Utilizator
- Navigation intuitivă cu React Navigation
- Feedback vizual (vibrații, animații, loading states)
- Loading states elegante cu Lottie animations
- Error handling friendly cu mesaje clare
- Suport complet pentru dark mode ready
- Transitions fluide între ecrane

#### Accesibilitate
- Scrollable pe toate ecranele
- Keyboard avoiding views inteligente
- Touch targets optimizate (min 44x44pt)
- Suport pentru toate dimensiunile de ecrane
- Suport pentru screen readers

---

## 📸 Screenshots

> **Notă**: Adaugă screenshot-uri ale aplicației aici pentru a arăta interfața utilizatorului.

---

## 🏗️ Arhitectură

### Structura Proiectului

```
Lavial/
├── src/
│   ├── screens/              # Ecrane principale
│   │   ├── SearchScreen.tsx          # Căutare rută și dată
│   │   ├── TripDetailsScreen.tsx    # Detalii cursă selectată
│   │   ├── PassengerScreen.tsx      # Formular date pasager
│   │   ├── CheckoutScreen.tsx       # Checkout și plată Stripe
│   │   ├── TicketsScreen.tsx        # Lista bilete salvate
│   │   └── TicketDetailScreen.tsx   # Detalii bilet individual
│   │
│   ├── navigation/           # Configurație navigare
│   │   └── AppNavigator.tsx  # Stack Navigator setup
│   │
│   ├── api/                  # API calls și integrare backend
│   │   ├── backend.ts        # Backend API (cities, trips, bookings)
│   │   └── payments.ts       # Stripe payment integration
│   │
│   ├── components/           # Componente reutilizabile
│   │   └── profile/
│   │       └── PriceDisplay.tsx  # Componentă afișare preț
│   │
│   ├── storage/              # Storage logic
│   │   └── tickets.ts        # Gestionare bilete salvate
│   │
│   ├── utils/                # Utilități și helpers
│   │   ├── storage.ts        # AsyncStorage wrapper
│   │   ├── recentCities.ts   # Istoric orașe recente
│   │   └── ticketPdf.ts      # Generare PDF pentru bilete
│   │
│   └── styles/               # Stiluri globale
│       └── theme.ts          # Paletă culori, gradients, shadows
│
├── assets/                   # Resurse statice
│   ├── fonts/               # Clash Grotesk font family (6 variante)
│   ├── images/              # Imagini, iconuri, logo
│   └── animation.json       # Lottie animations
│
├── eas-hooks/               # EAS Build hooks
│   └── eas-build-pre-install.sh
│
├── App.tsx                   # Entry point aplicație
├── app.config.js            # Expo configuration
├── eas.json                  # EAS Build configuration
├── babel.config.js          # Babel configuration
├── tsconfig.json            # TypeScript configuration
├── package.json             # Dependencies și scripts
├── .env.example             # Template pentru variabile de mediu
└── README.md                # Documentație
```

### Flow Aplicație

```
┌─────────────────┐
│  Search Screen  │ ← Punct de intrare
└────────┬────────┘
         │ (selectează ruta, data)
         ↓
┌─────────────────┐
│ Trip Details    │ ← Afișează detalii cursă
│    Screen       │
└────────┬────────┘
         │ (confirma cursă)
         ↓
┌─────────────────┐
│  Passenger      │ ← Completează date pasager
│    Screen       │
└────────┬────────┘
         │ (completează date)
         ↓
┌─────────────────┐
│   Checkout      │ ← Plată Stripe
│    Screen       │
└────────┬────────┘
         │ (plată reușită)
         ↓
┌─────────────────┐
│ Ticket Saved    │ ← Salvare locală
│   Locally       │
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│  Tickets Screen │ ← Lista bilete
│  / Ticket Detail│ ← Detalii bilet
└─────────────────┘
```

---

## 🛠️ Tech Stack

### Core Technologies

| Tehnologie | Versiune | Utilizare |
|------------|----------|-----------|
| **React Native** | 0.79.6 | Framework mobile cross-platform |
| **Expo SDK** | 53.0 | Development platform și tooling |
| **TypeScript** | 5.8 | Type safety și developer experience |
| **React** | 19.0.0 | UI library |
| **React Navigation** | 6.x | Navigation system |

### Key Libraries

| Librărie | Utilizare |
|----------|-----------|
| **@stripe/stripe-react-native** | Payment processing și Apple Pay |
| **@react-navigation/native-stack** | Stack navigation |
| **@react-native-community/datetimepicker** | Date selection |
| **react-native-calendars** | Calendar component |
| **expo-print** | PDF generation |
| **expo-sharing** | File sharing (PDF, images) |
| **react-native-qrcode-svg** | QR code generation |
| **@react-native-async-storage/async-storage** | Local storage |
| **expo-linear-gradient** | Gradient effects |
| **lottie-react-native** | Animations |
| **date-fns** | Date utilities și formatting |
| **crypto-js** | Encryption utilities |
| **uuid** | Unique ID generation |

### Development Tools

- **EAS Build** - Cloud builds pentru iOS și Android
- **Expo CLI** - Development server și tooling
- **TypeScript** - Static typing
- **Babel** - JavaScript compiler
- **Metro** - JavaScript bundler

---

## 📦 Instalare

### Pre-requisite

Înainte de a începe, asigură-te că ai instalat:

- **Node.js** >= 18.0.0 ([Download](https://nodejs.org/))
- **npm** >= 8.0.0 sau **yarn**
- **Expo CLI** (global) - `npm install -g expo-cli`
- **EAS CLI** (pentru builds) - `npm install -g eas-cli`
- **Git** ([Download](https://git-scm.com/))

Pentru development local:
- **iOS**: Xcode (doar pe macOS)
- **Android**: Android Studio

### Setup Pas cu Pas

1. **Clonează repository-ul**
   ```bash
   git clone <repository-url>
   cd Lavial
   ```

2. **Instalează dependențele**
   ```bash
   npm install --legacy-peer-deps
   ```
   
   > **Notă**: Folosim `--legacy-peer-deps` pentru a rezolva conflictele de dependențe.

3. **Configurează environment variables**
   
   Creează un fișier `.env` în root-ul proiectului:
   ```bash
   cp .env.example .env
   ```
   
   Apoi editează `.env` și adaugă valorile tale:
   ```env
   EXPO_STRIPE_PUBLISHABLE_KEY=pk_test_your_key_here
   EXPO_STRIPE_MERCHANT_ID=merchant.your.merchant.id
   EXPO_SERVER_URL=https://your-backend-url.com/api
   ```
   
   > **⚠️ IMPORTANT**: Nu comita niciodată fișierul `.env` în Git! Este deja inclus în `.gitignore`.

4. **Pornește development server**
   ```bash
   npm start
   # sau
   expo start
   ```

5. **Rulează pe device/simulator**
   
   **Pentru iOS:**
   ```bash
   npm run ios
   # sau
   expo run:ios
   ```
   
   **Pentru Android:**
   ```bash
   npm run android
   # sau
   expo run:android
   ```
   
   **Pentru Expo Go:**
   - Scanează QR code-ul din terminal cu aplicația Expo Go (iOS/Android)

---

## ⚙️ Configurare

### Environment Variables

Aplicația folosește următoarele variabile de mediu (definite în `.env`):

| Variable | Descriere | Exemplu | Obligatoriu |
|----------|-----------|---------|-------------|
| `EXPO_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key | `pk_test_...` sau `pk_live_...` | ✅ Da |
| `EXPO_STRIPE_MERCHANT_ID` | Stripe Merchant ID (pentru Apple Pay) | `merchant.com.example` | ⚠️ Opțional |
| `EXPO_SERVER_URL` | Backend API URL | `https://api.example.com/api` | ✅ Da |
| `EXPO_STRIPE_RETURN_URL` | Stripe return URL scheme | `lavialapp://stripe-redirect` | ⚠️ Opțional |
| `EXPO_DEFAULT_BILLING_NAME` | Nume default pentru testare | `John Doe` | ⚠️ Opțional |
| `EXPO_DEFAULT_BILLING_EMAIL` | Email default pentru testare | `john@example.com` | ⚠️ Opțional |

### Obținere Chei Stripe

1. Creează un cont pe [Stripe Dashboard](https://dashboard.stripe.com/)
2. Navighează la **Developers** → **API keys**
3. Copiază **Publishable key** (pentru development folosește `pk_test_...`)
4. Pentru production, folosește `pk_live_...`

### Configurare Backend

Aplicația necesită un backend API care să ofere următoarele endpoint-uri:

- `GET /api/cities` - Lista orașelor disponibile
- `GET /api/destinations/:from` - Destinații disponibile pentru un oraș
- `POST /api/trips/search` - Căutare curse
- `POST /api/bookings` - Creare rezervare
- `POST /api/payments/payment-sheet` - Generare payment sheet Stripe
- `GET /api/routes/:from/:to/student-discount` - Discount studenți
- `GET /api/routes/:from/:to/available-days` - Zile disponibile

---

## 🚀 Utilizare

### Development

1. **Start Metro Bundler**
   ```bash
   npm start
   ```

2. **Scan QR code** cu Expo Go app sau
3. **Run pe simulator/emulator**
   ```bash
   npm run ios      # iOS Simulator
   npm run android  # Android Emulator
   ```

### Scripts Disponibile

| Script | Descriere |
|--------|-----------|
| `npm start` | Pornește Expo dev server |
| `npm run ios` | Rulează pe iOS simulator |
| `npm run android` | Rulează pe Android emulator |
| `npm run web` | Rulează pe web browser |

### Hot Reload

Aplicația suportă hot reload automat. Modificările în cod vor fi reflectate imediat în aplicație.

---

## 🏗️ Build pentru Production

Pentru instrucțiuni detaliate despre build și deploy, vezi [BUILD_GUIDE.md](./BUILD_GUIDE.md).

### Quick Start

#### Android (AAB pentru Google Play)
```bash
eas build --platform android --profile production
```

#### iOS (pentru App Store)
```bash
eas build --platform ios --profile production
```

### EAS Secrets

**⚠️ IMPORTANT**: Pentru production, folosește EAS Secrets în loc de variabile hardcodate:

```bash
# Setare secret Stripe
eas secret:create --scope project --name EXPO_STRIPE_PUBLISHABLE_KEY --value pk_live_...

# Setare secret Merchant ID
eas secret:create --scope project --name EXPO_STRIPE_MERCHANT_ID --value merchant.your.id

# Setare secret Backend
eas secret:create --scope project --name EXPO_SERVER_URL --value https://api.example.com/api
```

---

## 🔐 Securitate

### Best Practices Implementate

- ✅ **Environment Variables**: Toate cheile și URL-urile sensibile sunt în variabile de mediu
- ✅ **Gitignore**: Fișierele `.env` sunt excluse din Git
- ✅ **EAS Secrets**: Pentru production, folosim EAS Secrets
- ✅ **Stripe Integration**: Plăți procesate securizat prin Stripe (PCI compliant)
- ✅ **HTTPS Only**: Toate request-urile API sunt prin HTTPS
- ✅ **Local Storage**: Bilete stocate local, nu pe server (privacy)

### ⚠️ Avertismente Importante

1. **Nu comita niciodată**:
   - Fișiere `.env`
   - Chei API sau tokens
   - Credențiale de backend
   - Certificates sau keys

2. **Verifică înainte de commit**:
   ```bash
   git status
   git diff
   ```

3. **Folosește EAS Secrets** pentru production builds

4. **Rotate chei** dacă sunt expuse accidental

---

## 📱 Funcționalități Detaliate

### 1. Căutare Rută

- **Selectare Oraș**: Modal cu listă completă de orașe disponibile din backend
- **Validare Destinații**: Doar destinații valide pentru orașul selectat
- **Istoric Recent**: Acces rapid la selecții recente (stocat local)
- **Swap Button**: Inversare rapidă între origine și destinație
- **Date Picker**: Validare automată (nu permite date trecute)
- **Calendar**: Zile disponibile marcate pentru ruta selectată

### 2. Detalii Cursă

- **Informații Complete**: Preț, timpuri, stații, durată
- **Multi-Currency**: Suport pentru RON, EUR, etc. (din backend)
- **Animații**: Card slide-up și fade-in elegante
- **Design Modern**: Gradient-uri și shadow-uri premium

### 3. Date Pasager

- **Formular Intuitiv**: Nume, prenume, email, telefon, ID student (opțional)
- **Validare Real-time**: Feedback imediat pentru fiecare câmp
- **Design Responsive**: Scrollable pe toate ecranele
- **Keyboard Handling**: Keyboard avoiding views inteligente

### 4. Checkout & Plată

- **Integrare Stripe**: Payment Sheet complet cu toate opțiunile
- **Discount Studenți**: 25% discount cu ID student validat
- **Rezumat Comandă**: Breakdown detaliat al prețului (bază, taxe, discount)
- **Securitate**: Plăți securizate prin Stripe (nu procesăm carduri direct)
- **Apple Pay / Google Pay**: Suport pentru plăți mobile

### 5. Gestionare Bilete

- **Salvare Offline**: Bilete salvate în AsyncStorage
- **QR Code**: Generare automată pentru validare
- **Export PDF**: Export profesional cu toate detaliile
- **Export Imagine**: Share ca imagine
- **Gestionare**: Ștergere individuală sau în masă
- **Căutare**: Filtrare bilete după oraș, dată, etc.

---

## 🎨 Design System

### Paletă Culori

Aplicația folosește o paletă modernă și sofisticată:

- **Primary**: Gradient-uri premium (custom per screen)
- **Background**: `#f8fafc` (light mode)
- **Text Primary**: `#1e293b` (dark gray)
- **Text Secondary**: `#64748b` (medium gray)
- **Accent**: Culori dinamice bazate pe context
- **Error**: `#ef4444` (red)
- **Success**: `#10b981` (green)

### Tipografie

- **Font Family**: Clash Grotesk
  - Regular, Medium, Semibold, Bold
  - Extralight, Light pentru text secundar
- **Sizes**: Consistent scale (12, 14, 16, 18, 20, 24, 32)

### Componente

- **Cards**: Rounded corners (12-16px), shadows, gradients
- **Buttons**: Gradient backgrounds, press animations, loading states
- **Inputs**: Modern design cu icons, validation states
- **Modals**: Blur backgrounds, slide animations

---

## 🧪 Testing

### Manual Testing Checklist

- [ ] Căutare rută funcționează corect
- [ ] Validare date (nu permite date trecute)
- [ ] Plăți Stripe funcționează (test mode)
- [ ] Bilete se salvează offline
- [ ] QR code se generează corect
- [ ] PDF export funcționează
- [ ] Multi-currency display corect
- [ ] Student discount se aplică corect
- [ ] Navigation între ecrane fluidă
- [ ] Keyboard handling corect

---

## 🐛 Troubleshooting

### Probleme Comune

**Metro bundler nu pornește**
```bash
# Clear cache
npm start -- --clear
# sau
expo start -c
```

**Dependențe conflict**
```bash
rm -rf node_modules package-lock.json
npm install --legacy-peer-deps
```

**iOS build fails**
```bash
cd ios
pod install
cd ..
```

**Android build fails**
```bash
cd android
./gradlew clean
cd ..
```

**TypeScript errors**
- Verifică că `tsconfig.json` este configurat corect
- Reîncarcă TypeScript Server în IDE (Cmd+Shift+P → "TypeScript: Restart TS Server")

**Environment variables nu se încarcă**
- Verifică că fișierul `.env` există în root
- Verifică că `babel.config.js` include plugin-ul `react-native-dotenv`
- Restart Metro bundler după modificări `.env`

---

## 🤝 Contribuții

Contribuțiile sunt binevenite! Pentru a contribui:

1. Fork repository-ul
2. Creează o branch pentru feature (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push la branch (`git push origin feature/AmazingFeature`)
5. Deschide un Pull Request

### Guidelines

- Folosește TypeScript pentru toate fișierele noi
- Urmează codul existent style
- Adaugă comentarii pentru logica complexă
- Testează pe iOS și Android înainte de PR

---

## 📄 Licență

Acest proiect este proprietar. Toate drepturile rezervate.

---

## 👥 Echipa

Dezvoltat cu ❤️ de Gorbenco Chiril

---

## 📞 Contact & Support

Pentru întrebări sau suport:
- **Email**: rezervari.lavial@gmail.com
- **Website**: https://lavial.ro

---

## 🙏 Mulțumiri

- **Expo** pentru platforma excelentă de development
- **Stripe** pentru soluția de plăți securizate
- **React Native Community** pentru librăriile utile
- **Clash Grotesk** pentru tipografia elegantă

---

## 📚 Resurse Utile

- [Expo Documentation](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [Stripe React Native](https://stripe.dev/stripe-react-native/)
- [React Navigation](https://reactnavigation.org/)

---

<div align="center">

**Made with ❤️ using React Native & Expo**

[⬆ Back to Top](#-lavial)

</div>
