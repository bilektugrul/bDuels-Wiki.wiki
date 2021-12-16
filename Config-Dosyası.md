# Config Dosyası
Config dosyası, eklenti çalışırken kullanılan her ayarı içerir ve tamamen düzenlenebilir. Herhangi bir bozulma durumunda, dosyayı silip sunucuyu yeniden başlatırsanız, dosya yeniden oluşacaktır.

## Ayar isimleri neden İngilizce?
Bir geliştirici alışkanlığı.

## Doğru eşya ID'lerini nerden bulabilirim?
1.8.8 için **[buradan](https://jd.andross.fr/1.8.8/org/bukkit/Material.html)**<br>
1.12.2 için **[buradan](https://jd.andross.fr/1.12.2/org/bukkit/Material.html)**<br>
1.16.5 için **[buradan](https://jd.andross.fr/1.16.5/org/bukkit/Material.html)**<br>
1.17 için **[buradan](https://jd.andross.fr/1.17/org/bukkit/Material.html)**<br>
Son sürüm için **[buradan](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)**

# Ayarlar

## language
Eklenti farklı bir dile çevrilmişse ve ``bDuels/languages`` klasöründe farklı bir dil dosyası bulunuyorsa, o dosyanın dilini buraya yazarak, çevrilmiş dili kullanabilirsiniz.<br>
Örnek: ``bDuels/languages/language_en.yml`` şeklinde bir dosya var ise, config dosyasındaki ``language`` ayarını ``en`` yaparak, o dosyanın içeriğini diliniz olarak kullanabilirsiniz.

## custom-placeholders
Burada oluşturduğunuz placeholderleri bDuels'in her yerinde kullanabilirsiniz. (``%<placeholder adı>%``)<br>
Bu placeholderleri, PlaceholderAPI aracılığı ile başka eklentilerde de kullanabilirsiniz. (``%bduels_custom_<placeholder adı>%``)<br>
Kendi placeholderinizi oluşturmak için: ``'placeholder_adı': 'placeholder içeriği'``

## database
Burada MySQL veritabanı bilgilerinizi doldurabilirsiniz. Eğer ``enabled: true`` değilse bDuels istatistik tutmayacaktır ve istatistikler sunucu her yeniden başladığında sıfırlanacaktır.

### database-type

Kullanılacak veri tabanı türünü belirler.<br>
**FLAT**: Eklentinin klasöründe ``players/<uuid>.yml`` şeklinde dosyalarda oyuncuların istatistiklerini tutar.<br>
**MYSQL**: ``mysql-settings`` bölümünde belirlediğiniz bilgilere göre MySQL veritabanına bağlanarak istatistikleri orada tutar.

## titles
Title olarak yollanan mesajların ekstra ayarlarını buradan yapabilirsiniz.<br>
Buradaki tüm ayarlar tick bazındadır. (20 tick = 1 saniye) 

### fade-in
Titlenin oyuncunun ekranına giriş süresi.
### stay 
Titlenin oyuncunun ekranında kalma süresi.
### fade-out
Titlenin oyuncunun ekranından çıkış süresi.

## in-game-settings

### Modlar
**ONLY_WITH_PERMISSION**: Bu modu yazdığınızda, işlemi sadece yetkisi olan kişiler yapabilir. Gereken yetkiler:
| İşlem       | Gereken Yetki
| ----------- | -----------
| can-break-blocks | bduels.can-break-blocks
| can-place-blocks | bduels.can-place-blocks
| can-use-command  | bduels.can-use-command
| can-drop-item    | bduels.can-drop-item
| can-teleport     | bduels.can-teleport

**EVERYONE**: Bu modu yazdığınızda, işlemi herkes yapabilir.<br>
**NEVER**: İşlemi kimse yapamaz.<br>

### can-break-blocks
Maç sırasında oyuncuların blok kırıp kıramayacağını belirler.

### can-place-blocks
Maç sırasında oyuncuların blok koyup koyamayacağını belirler.

### can-use-command
Maç sırasında oyuncuların komut kullanıp kullanamayacağını belirler.

### can-drop-item
Maç sırasında oyuncuların yere eşya atıp atamayacağını belirler.

### can-teleport
Maç sırasında oyuncuların ender pearl kullanarak ışınlanıp ışınlamayacağını belirler.

## whitelisted-blocks
Maç oynarken koyulabilecek ve sonrasında arenadan silinecek olan blokların listesi.<br>
Bu listedeki blokları arenalarınızda kullanmamalısınız. İlk maç sonrasında yok olacaklardır.

## start-countdown
Maç başlarken kaç saniye geri sayım yapılacağını belirler.

## other-stats-require-permission
Bir oyuncu /duelstats komutunu kullanarak başka bir oyuncunun istatistiğine bakmak istediğinde, eklentinin, komutu kullanan oyuncunun ``bduels.otherstats`` yetkisine olup olmadığını kontrol etmesini sağlar. <br>
Özetle: ``true`` olarak kalırsa, bir oyuncu başkasının istatistiğine bakmak istediğinde, ``bduels.otherstats`` yetkisine sahip olması gerekir. <br>
Eğer ``false`` ise, herkes herkesin istatistiğine bakabilir.

## request-gui-name
Düello menüsünün ismini belirler.

## request-cancel-item
Düello menüsünde, düelloyu iptal etmek için kullanılacak olan eşyanın verilerini belirler.

## mid-item
Düello menüsünün ortasına çizgi olarak çekilecek eşyanın ayarları.

## not-ready-item
Düello menüsünde, oyuncu hazır değilken gözükecek eşyanın ayarları.

## ready-item
Düello menüsünde, oyuncu hazırken gözükecek eşyanın ayarları.

## money-bet
Burada, oyuncuların düello menüsünde ortaya koyacakları parayı arttırmasını sağlayan eşyaları ayarlarsınız.<br>
En fazla 4 adet olabilir.