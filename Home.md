# C# Dilinde Enumaration (Enum) Yapıları Kullanarak Kod Yükünden Kurtulma

Enumaration ya da Enum, yazılımda kullanılacak değişkenlerin alabileceği değerlerin her zaman aynı olduğu durumlarda kullanılır. Yazılan kodun daha okunaklı ve düzenli olmasını sağlar. En genel haliyle "enum" yapısı aşağıdaki gibi ifade edilir:


`public enum Bitki`
`{`
   `Bugday = 1, Misir = 2, Arpa = 3, Aycicegi = 4, Mercimek = 5`
`}`


`string[] Bitkiler = Enum.Getnames(typeof(Bitki));`


Bu kod ‘Bitki’ isimli "enum"daki sabitleri yani tanımlanan bitkileri ‘Bitkiler’ adlı diziye atar.
