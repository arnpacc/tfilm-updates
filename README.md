# tfilm-updates

مخزن عمومی انتشار نسخه‌های اپلیکیشن اندروید و اندروید تی‌وی **tfilm**.

## ساختار مخزن

```text
tfilm-updates/
├── update.json
└── releases/
    └── tfilm-vX.Y.Z-release.apk
```

## مراحل انتشار نسخه جدید

1. نسخه جدید را در پروژه بسازید تا فایل `tfilm-vX.Y.Z-release.apk` تولید شود.
2. مقدار SHA-256 فایل APK را محاسبه کنید:
   - در لینوکس/مک: `sha256sum tfilm-vX.Y.Z-release.apk`
   - در ویندوز (PowerShell): `Get-FileHash tfilm-vX.Y.Z-release.apk -Algorithm SHA256`
3. فایل APK را در مسیر `releases/` این مخزن قرار دهید.
4. فایل `update.json` را با `versionCode`، `versionName`، `fileName`، لینک مستقیم دانلود از شاخه `main` (`https://raw.githubusercontent.com/arnpacc/tfilm-updates/main/releases/<filename>`)، `sha256` و `changelog` بروزرسانی و Commit کنید.
