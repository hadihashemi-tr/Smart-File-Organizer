# Smart File Organizer

![Version](https://img.shields.io/badge/version-1.0-blue)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Interface](https://img.shields.io/badge/interface-Türkçe-green)

**Akıllı Dosya Düzenleyici** — Windows için ücretsiz otomatik dosya düzenleme programı. İndirilenler ve diğer klasörlerdeki karışık dosyaları uzantılarına göre 10 kategoriye ayırır ve ilgili klasörlere taşır. Excel VBA altyapısıyla çalışır.

[Resmi tanıtım sitesi](https://hadi-smart-file-organizer.hadihashemi-tr.chatgpt.site)

## Türkçe

### Özellikler

- Dosyaları uzantılarına göre otomatik sınıflandırma.
- 10 farklı dosya kategorisi.
- Hedef klasörleri otomatik oluşturma.
- Kaynak ve hedef klasör seçimi.
- Son seçilen klasörleri hatırlama.
- Aynı klasör içerisinde düzenleme desteği.
- Mevcut dosyaların üzerine yazmadan çalışma.
- Gizli, sistem ve geçici Office dosyalarını hariç tutma.
- İşlem öncesi kullanıcı onayı.
- İlerleme çubuğu, başarı ve hata sayaçları.
- Zaman damgalı işlem kayıtları.
- Ayrı Excel oturumunda bağımsız form görünümü.

### Dosya kategorileri

| Kategori | Örnek uzantılar |
|---|---|
| Belgeler | DOC, DOCX, TXT, RTF |
| Excel | XLS, XLSX, XLSM, CSV |
| PDF | PDF |
| Sunumlar | PPT, PPTX |
| Resimler | JPG, PNG, GIF, HEIC |
| Videolar | MP4, MOV, AVI, MKV |
| Müzikler | MP3, WAV, FLAC |
| Arşivler | ZIP, RAR, 7Z |
| Programlar | EXE, MSI, MSIX |
| Diğer | Tanımlanmamış uzantılar |

### Sistem gereksinimleri

Windows ve masaüstü Microsoft Excel.

Excel Online ve macOS desteklenmez.

### İndirme ve kurulum

- [v1.0 — SmartFileOrganizer.xlsm indir](https://github.com/hadihashemi-tr/Smart-File-Organizer/releases/download/v1.0/SmartFileOrganizer.xlsm)
- [Tüm sürümler](https://github.com/hadihashemi-tr/Smart-File-Organizer/releases)

Ek bir yazılım kurulumu gerekmez.

1. SmartFileOrganizer.xlsm dosyasını indirin.
2. Dosyaya sağ tıklayıp Özellikler bölümünü açın.
3. Varsa Engellemeyi kaldır seçeneğini işaretleyin.
4. Dosyayı Microsoft Excel ile açın.
5. Dosyanın kaynağına güveniyorsanız makroları etkinleştirin.
6. Gerekirse karşılama ekranındaki Başlat düğmesine basın.

Tüm makroları genel olarak etkinleştirmeniz önerilmez.

### Kullanım

1. Kaynak klasörü seçin.
2. Hedef klasörü seçin.
3. Dosyaları Düzenle düğmesine basın.
4. İşlemi onaylayın.
5. İşlem sonuçlarını kontrol edin.

### Bağımsız çalışma

İsteğe bağlı olarak Excel'in /x parametresiyle ayrı bir Excel oturumunda çalıştırılabilir.

### Önemli bilgiler

- Dosyalar kopyalanmaz, taşınır.
- Otomatik geri alma özelliği bulunmaz.
- Alt klasörlerin içeriği işlenmez.
- Aynı isimli hedef dosyaların üzerine yazılmaz.
- Başka çalışma kitapları aynı Excel oturumunda açıksa Excel görünür kalabilir.

## English

**Smart File Organizer** is a free automatic file organizer for Windows. It sorts files in Downloads and other folders by extension into 10 categories, moving them into the appropriate folders. It runs on Excel VBA.

[Official product website](https://hadi-smart-file-organizer.hadihashemi-tr.chatgpt.site)

### Features

- Automatic file classification by extension.
- 10 predefined file categories.
- Automatic destination folder creation.
- Source and target folder selection.
- Persistent folder settings.
- Same-folder organization support.
- Duplicate file protection.
- Hidden, system and temporary Office file filtering.
- Confirmation before moving files.
- Real-time progress bar and file counters.
- Timestamped operation logs.
- Optional independent Excel instance.

### System requirements

Windows and Microsoft Excel desktop application.

Excel Online and macOS are not supported.

### Download and installation

- [v1.0 — Download SmartFileOrganizer.xlsm](https://github.com/hadihashemi-tr/Smart-File-Organizer/releases/download/v1.0/SmartFileOrganizer.xlsm)
- [All releases](https://github.com/hadihashemi-tr/Smart-File-Organizer/releases)

No additional software installation is required.

1. Download SmartFileOrganizer.xlsm.
2. Right-click the file and open Properties.
3. Select Unblock if available.
4. Open the file in Microsoft Excel.
5. Enable macros only if you trust the file source.
6. Click Start on the Welcome worksheet if necessary.

Enabling all macros globally is not recommended.

### Usage

1. Select the source folder.
2. Select the target folder.
3. Click the organize button.
4. Confirm the operation.
5. Review the operation results.

### Independent startup

The application can optionally run in a separate Excel instance using the /x parameter.

### Important notes

- Files are moved, not copied.
- Automatic undo is not available.
- Subfolders are not processed recursively.
- Existing destination files are never overwritten.
- Excel may remain visible when other workbooks are open in the same instance.

## Version History

### v1.0

- Initial version.
- Automatic file organization.
- Persistent folder settings.
- Duplicate protection.
- Progress tracking and operation logs.

## Developer

**Hadi Hashemi**

[GitHub Profile](https://github.com/hadihashemi-tr)

## License

Free to use. Proprietary software.

Copyright © 2026 Hadi Hashemi. All rights reserved.
