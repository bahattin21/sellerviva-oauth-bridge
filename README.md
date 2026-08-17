# Sellerviva OAuth köprüsü

eBay, OAuth onayından sonra tarayıcıyı **sabit ve HTTPS** bir adrese döndürür. Geliştirme
makinesindeki `http://localhost` böyle bir adres olamaz. Bu depo, o sabit adresi sağlayan **tek
sayfalık statik bir köprüdür**: eBay buraya döner, sayfa da tarayıcıyı — sorgu dizesini (`code`,
`state`) olduğu gibi koruyarak — yerel API'ye taşır.

```
eBay onayı → https://<kullanıcı>.github.io/sellerviva-oauth-bridge/?code=…&state=…
           → http://localhost:3001/ebay/callback?code=…&state=…
```

## Güvenlik

- Hedef adres **sabit kodlanmıştır** (`http://localhost:3001/ebay/callback`). Adresten hedef
  okunmaz; bu sayfa bir **açık yönlendirici (open redirect) değildir**.
- Sayfa hiçbir yere veri **göndermez**, çerez yazmaz, dış betik yüklemez, analitik içermez.
- Yetkilendirme kodu tek kullanımlıktır ve birkaç dakikada geçersizleşir.
- ⚠️ Sorgu dizesi, GitHub Pages'in sunucu kayıtlarına düşer. Bu köprü **yalnız geliştirme/Sandbox
  içindir**. Canlı ortamda dönüş adresi, uygulamanın kendi alan adındaki gerçek sunucusu olmalıdır.

## Kurulum

1. Bu depo GitHub Pages ile yayınlanır (Settings › Pages › Branch: `master`, klasör `/`).
2. eBay geliştirici panelinde RuName'in **auth accepted URL** alanına Pages adresi yazılır.
3. `EBAY_RU_NAME` **değişmez** — Sellerviva tarafında kod değişikliği gerekmez.

## Yerel API başka portta çalışıyorsa

`index.html` içindeki `HEDEF` sabitini güncelle.
