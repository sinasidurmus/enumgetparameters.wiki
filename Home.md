# C# Dilinde Enumaration (Enum) Yapıları Kullanarak Kod Yükünden Kurtulma

Enumaration ya da Enum, yazılımda kullanılacak değişkenlerin alabileceği değerlerin her zaman aynı olduğu durumlarda kullanılır. Yazılan kodun daha okunaklı ve düzenli olmasını sağlar. En genel haliyle "enum" yapısı aşağıdaki gibi ifade edilir:

`public enum Bitki`
`{`
   `Bugday = 1, Misir = 2, Arpa = 3, Aycicegi = 4, Mercimek = 5`
`}`

`string[] Bitkiler = Enum.Getnames(typeof(Bitki));`

Bu kod ‘Bitki’ isimli "enum"daki sabitleri yani tanımlanan bitkileri ‘Bitkiler’ adlı diziye atar.

Yazdığımız kodda sık kullandığımız ifadelere belirli numaralar vererek ihtiyaç duyduğumuzda çağırmak ya da veri kaydı sırasında uzun ifadeler yerine onu tanımlayan eden numarayı kaydetmek mantıklı bir davranış olacaktır. Kaydettiğimiz sayının tanımladığı ifadeyi "enum" yapısı kullanarak çağırabiliriz. Aşağıda belirtilen "enum" bu amaçla oluşturulmuştur.

``        public enum Durumlar``
        ``{``
            ``[Description("Hurdaya Ayrıldı")]``
            ``hurdayaAyrildi = 10,``
            ``[Description("Bakım Yapılıyor")]``
            ``bakimYapiliyor = 15,``
            ``[Description("Tamir Ediliyor")]``
            ``tamirEdiliyor = 30,``
            ``[Description("Sorun Çözüldü")]``
            ``sorunCozuldu = 40,``
            ``[Description("Ürün Teslim Edildi")]``
            ``urunTeslimEdildi = 50``
        ``}``


