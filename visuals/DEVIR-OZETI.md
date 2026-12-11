# AlpenTheorie C1/D1 – Görsel devir özeti

**Durum (11 Aralık 2026):** Görsel çalışması durduruldu. Son doğrulanmış görsel partisi 42; ana dala birleştirilmedi.

- 210 WebP dosyası, 211 soru-görsel eşleşmesi. Bir görsel iki soruda kullanılıyor.
- 7 zorunlu görsel, 135 isteğe bağlı soru görseli ve 69 yalnızca cevap sonrası gösterilen görsel.
- 211 eşleşmenin dosya SHA-256 değerleri doğrulandı. Bu statik görsel denetimidir; fiziksel cihaz testi değildir.

## Entegrasyon

- [Görsel manifesti](question-to-visual.json): Soru ID’si, dosya yolu, gösterim kuralı, SHA-256, alt metin ve lisans kaydı.
- [WebP dosyaları](assets/): Eşleştirmeyi dosya adından tahmin etmeyin; manifestteki yolu kullanın.
- [Görsel ihtiyaç sınıflandırması](visual-need-classification.json): İlk planlama kaydıdır; son eşleşmeler için manifest esastır.

| Manifest alanı | Gösterim |
| --- | --- |
| `REQUIRED_QUESTION_IMAGE` | Soru sırasında. Dosya yoksa veya açılamıyorsa ilgili soru sınavda gösterilmemeli. |
| `QUESTION_CONTEXT_ONLY`, `OPTIONAL_QUESTION_CONTEXT` | Soru sırasında isteğe bağlı bağlam. |
| `FEEDBACK_ONLY`, `OPTIONAL_EXPLANATION_ONLY` | Yalnızca cevap kaydedildikten sonra. Görsel ve alt metin önceden gösterilmemeli. |

Dağıtımda lisans ve atıf kayıtlarını koruyun. Entegrasyondan önce yedi zorunlu görseli fiziksel telefonda, küçük ekran ve yakınlaştırma ile doğrulayın.

[Sabit görsel teslimi](https://github.com/swisstheorie/alpentheorie-c1-d1-questions/commit/3e2af83cea6c52f8e877333b82db4531e3a9f83f).
