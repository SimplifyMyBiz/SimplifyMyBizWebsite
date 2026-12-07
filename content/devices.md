---
title: "Device guide: laptops, iPhones and security keys"
description: "The laptops, phones and security keys we recommend for your team: Chromebook or MacBook, iPhone 15 or newer, and a YubiKey for every device. And why we never recommend Windows or Android."
# Built from the same blocks as the homepage (themes/smb/layouts/_partials/blocks/).
blocks:

  - type: hero
    eyebrow: "Device guide"
    heading: "The right devices make security automatic."
    text: "Your email and documents are only as safe as the devices that open them. Here's what we recommend for your team, why, and what we never recommend."
    cta: { label: "Ask us about your team", href: "#contact" }
    secondary: { label: "Device FAQ", href: "#device-faq" }
    points:
      - "Chromebook or MacBook"
      - "iPhone"
      - "A YubiKey for every device"

  - type: compare
    id: laptops
    eyebrow: "Laptops"
    heading: "Chromebook or MacBook: both are great choices."
    text: "Both update themselves and encrypt everything, and if one goes missing, we cut it off from your email and documents in minutes. The right pick depends on the apps your team uses."
    items:
      - icon: laptop
        title: "Chromebook"
        badge: "Best for most teams"
        tagline: "The simple, secure way into your email and documents."
        facts:
          - label: "Best for"
            value: "Teams that live in Gmail, Docs, Sheets and web apps like QuickBooks Online."
          - label: "Which one"
            value: "Any Chromebook Plus."
        pros:
          - "Ransomware that locks up Windows PCs can't install on a Chromebook"
          - "Updates itself quietly in the background"
          - "Checks itself for tampering every time it starts"
          - "Your work lives in Google Drive, so a lost or broken Chromebook loses nothing"
          - "Up to 10 years of automatic updates"
        cons:
          - "No traditional desktop apps like full Adobe Creative Cloud or desktop QuickBooks"
      - icon: laptop
        title: "MacBook Air"
        badge: "Best for creative work"
        tagline: "Runs everything, lasts all day."
        bestFor: "Design, photos, video, or any app that only runs on a Mac."
        pros:
          - "Runs Mac desktop apps and everything in the browser"
          - "All-day battery and years of macOS updates"
          - "Encrypted out of the box"
        cons:
          - "Costs more up front"
          - "Updates need a restart, so we remind your team to install them"
    footnote: "Not sure? Tell us which apps your team uses every day and we'll tell you which one fits."

  - type: compare
    id: iphone
    tinted: true
    eyebrow: "Phones"
    heading: "iPhone or Android: this one's easy."
    text: "Your phone holds your email, your calendar and your sign-in. One of these is built to protect them. The other one isn't."
    items:
      - icon: phone
        title: "iPhone"
        badge: "Required for business"
        tagline: "Secure out of the box, updated for years."
        facts:
          - label: "Which one"
            value: "iPhone 15 or newer is fantastic."
        pros:
          - "Security updates straight from Apple for years, on every iPhone the same day"
          - "Every app is reviewed by Apple before it reaches the App Store"
          - "Each app runs walled off, so one bad app can't snoop on the rest"
          - "Face ID and encryption on by default"
          - "Find My: locate, lock or erase a lost iPhone"
          - "Works with passkeys and your security keys"
      - icon: phone
        title: "Android"
        badge: "Not allowed"
        verdict: "no"
        tagline: "Insecure, fragmented and full of junk."
        facts:
          - label: "On your business email and documents"
            value: "Not allowed. Personal life? Do what you want."
        cons:
          - "Security updates depend on the phone maker and your carrier, and often arrive late or never"
          - "Many phones stop getting security fixes years before they stop working"
          - "Home to the vast majority of phone malware"
          - "Apps can be installed from anywhere, not just the store"
          - "Bad apps keep slipping into the Google Play Store"
          - "Hundreds of makers, each shipping its own version stuffed with its own apps"

  - type: split
    id: keys
    eyebrow: "Security keys"
    heading: "Your password is your address. A security key is the deadbolt."
    text: "Think of your password like the address to your house. If someone gets it, they can show up at your door and try to get in. A security key is like adding a deadbolt that only opens with a key you carry. Even with your address, a stranger can't get past the deadbolt without the key in your hand."
    note: "No batteries, no apps, no codes to type."
    items:
      - "A tiny key that plugs into your laptop and iPhone"
      - "Touch it once to sign in"
      - "Someone with your password still can't get in"
      - "Fake websites can't trick it"

  - type: steps
    id: keys-how
    tinted: true
    eyebrow: "How it works"
    heading: "Signing in takes one extra second."
    items:
      - title: "Type your password"
        text: "Sign in to your email like you always do."
      - title: "Touch your key"
        text: "Touch the little gold edge of the key in your laptop, or plug it into your iPhone."
      - title: "You're in"
        text: "Your key proves it's really you. Anyone without it stays locked out."

  - type: features
    id: keys-why
    eyebrow: "Why you need one"
    heading: "A password alone isn't enough anymore."
    items:
      - icon: key
        title: "Passwords get stolen"
        text: "Passwords leak online, get guessed, or get typed into fake websites by mistake. Once someone has yours, they can try to get in."
      - icon: phone
        title: "Text-message codes can be stolen too"
        text: "Someone can trick your phone company into moving your number to their phone, and then they get your codes. Nobody can copy a key."
      - icon: shield
        title: "Fake websites get nothing"
        text: "A fake sign-in page can fool a person, but not a key. The key only works on the real website."
      - icon: admin
        title: "Invented by Google and Yubico"
        text: "Google teamed up with Yubico, a security company from Sweden, to invent these keys. Google gave one to every employee and later reported that not one of their work accounts was stolen by a fake sign-in page."
      - icon: check
        title: "Works almost everywhere"
        text: "The idea behind the keys is shared freely, so they work with Google, Apple and many websites you already use."
      - icon: vault
        title: "Required for admins"
        text: "Anyone who can change settings for your business must use a key. We recommend one for everybody."

  - type: split
    id: keys-pick
    reverse: true
    eyebrow: "The only key we recommend"
    heading: "YubiKey 5C Nano"
    text: "It's so small it stays plugged into your laptop's USB-C port all the time, so you never have to hunt for it. When you sign in, you just touch it. You'll want one for every laptop and iPhone on your team, plus a spare kept somewhere safe."
    note: "One for every device, plus a spare."
    image: "images/yubikey-5c-nano.jpg"
    imageAlt: "Two YubiKey 5C Nanos: one plugged into a laptop's USB-C port, one beside it"
    imageWidth: 600
    imageHeight: 500
    imageCredit: "Photo: Yubico"
    items:
      - "Stays in your USB-C port, always ready"
      - "Works with Chromebooks, MacBooks and iPhone 15 or newer"
      - "No battery, nothing to charge"
      - "Lose one? Your spare gets you in while we set up a new one"

  - type: checklist
    id: setup
    tinted: true
    numbered: true
    eyebrow: "Setting up"
    heading: "New device? You're ready to work in minutes."
    text: "We add your YubiKey to your account when we set you up. After that, every new device just asks you to sign in and touch your key."
    groups:
      - icon: phone
        title: "iPhone: install your work apps"
        items:
          - "Open the App Store and install Gmail, Google Calendar and Google Drive"
          - "Open Gmail, tap Sign in and choose Google"
          - "Type your work email and password"
          - "Plug your YubiKey into the iPhone's USB-C port and touch it"
          - "Open Calendar and Drive, tap your account, and you're in"
      - icon: laptop
        title: "MacBook: sign in to Chrome"
        items:
          - "Download Chrome from google.com/chrome and drag it into Applications"
          - "Open Chrome, click the profile icon at the top right and sign in with your work email"
          - "Type your password, then touch your YubiKey"
          - "When Chrome says your organization manages this profile, click Continue. That's us keeping it safe"
          - "Do all your work in this Chrome profile: Gmail, Calendar, Drive and Docs"
      - icon: laptop
        title: "Chromebook: honestly, that's it"
        items:
          - "Turn it on and connect to Wi-Fi"
          - "Sign in with your work email and password"
          - "Touch your YubiKey"
          - "There is no step 4. Your email, documents and Chrome are already waiting for you"
    footnote: "Stuck on a step? Email us and we'll walk through it with you."

  - type: faq
    id: device-faq
    tinted: false
    eyebrow: "Questions"
    heading: "Device questions, straight answers."
    items:
      - q: "Can we use Windows laptops?"
        a: "No. Windows is the most targeted desktop on the planet and a full-time job to keep patched. Chromebooks and MacBooks update themselves and stay out of trouble."
      - q: "Can my team use their personal iPhones?"
        a: "Yes, as long as it's an iPhone 15 or newer on the latest iOS. We manage the work account on it, not their personal photos or messages."
      - q: "Do we still need security keys if we use passkeys on our phones?"
        a: "Passkeys are great for everyday sign-in. Security keys are the backup that never needs charging or a signal, and the requirement for anyone with admin access."
      - q: "Do I really need a YubiKey for my iPhone too?"
        a: "Yes. One for every device you sign in on, so you're never locked out because your key is plugged into a different device."

  - type: cta
    id: contact
    heading: "Questions about your team's tech?"
    text: "Email us and we'll point you in the right direction."
---
