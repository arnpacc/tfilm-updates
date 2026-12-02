# tfilm-updates

مخزن عمومی انتشار نسخه‌های اپلیکیشن اندروید و اندروید تی‌وی **tfilm**.

## ساختار مخزن

```text
tfilm-updates/
├── update.json
└── releases/
    └── (فایل‌های APK را در بخش GitHub Releases آپلود کنید، نه مستقیم در Git)
```

## مراحل انتشار نسخه جدید

1. نسخه جدید را در پروژه بسازید تا فایل `tfilm-vX.Y.Z-release.apk` تولید شود.
2. مقدار SHA-256 فایل APK را محاسبه کنید:
   - در لینوکس/مک: `sha256sum tfilm-vX.Y.Z-release.apk`
   - در ویندوز (PowerShell): `Get-FileHash tfilm-vX.Y.Z-release.apk -Algorithm SHA256`
3. در GitHub در این مخزن یک **Release** جدید با تگ `vX.Y.Z` بسازید و فایل `tfilm-vX.Y.Z-release.apk` را به آن پیوست (Attach) کنید.
4. فایل `update.json` را با `versionCode`، `versionName`، `fileName`، لینک مستقیم دانلود GitHub Releases، `sha256` و `changelog` بروزرسانی و Commit کنید.
