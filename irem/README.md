Kısa kullanım

- Dosyalar: [irem/index.html](irem/index.html), [irem/style.css](irem/style.css), [irem/script.js](irem/script.js)
- `index.html` tarayıcıda açıldığında sabit bir karakter ve bir konuşma balonu görürsünüz.
- Soruları değiştirmek için geliştirici konsolunda aşağıdakini çalıştırın:

```js
setQuestions([
  'İlişki hakkında endişeli misin?',
  'Tatilde yurtdışına mı gidelim?',
  'Kedileri sever misin?'
]);
```

- Kullanıcı her butona tıkladığında cevaplar `answers` dizisine eklenir. Konsolda `getAnswers()` ile alınabilir.

Notlar
- Arka plandaki karakter sabittir; sadece `setQuestions` ile içerik değişir.
- İsterseniz `recordAnswer` içinde bir API çağrısı ekleyerek cevapları sunucuya gönderebilirsiniz.
 
Avatar / Karakter
- Sayfa, proje kökünde `character.png` adlı bir resim bulursa otomatik olarak yüklemeye çalışır.
- Tarayıcıdan anlık değiştirmek için sayfadaki "Karakter Yükle" düğmesini kullanın; PNG veya başka bir görüntü türünü seçebilirsiniz.
- İsterseniz kendi dosyanızı `character.png` olarak proje köküne koyabilirsiniz.


```js
setCharacterImageFromURL('https://site.com/your-avatar.png')
```
 
 Sorular
 - Proje köküne `questions.json` dosyası eklerseniz sayfa açıldığında otomatik olarak yüklenecektir. Örnek format: bir JSON dizi, her öğe bir soru.
 - Ben gönderdiğin soruları `questions.json` olarak kaydurdum; dosyayı düzenleyerek soruları değiştirebilirsin.
