## Komutlar
| Komut      | Komut Açıklaması | Gereken Yetki
| ----------- | ----------- | ----------- |
| /arena oluştur &lt;arena ismi> | Girilen isimle boş bir arena oluşturur.               | bduels.arena.admin              
| /arena sil &lt;arena ismi>     | Girilen isimde bir arena mevcut ise, o arenayı siler. | bduels.arena.admin
| /arena bilgi &lt;arena ismi>   | Girilen arenaya dair bilgileri gösterir.              | bduels.arena.admin
| /arena liste                   | Mevcut tüm arenaları gösterir.                        | bduels.arena.admin
| /arena ışınlan &lt;arena ismi> | Girilen arenaya ışınlanırsınız.                       | bduels.arena.admin
| /arena p1 &lt;arena ismi>      | Arenanın 1. oyuncusunun başlangıç noktasını <br> bulunduğunuz lokasyon olarak ayarlar. | bduels.arena.admin
| /arena p2 &lt;arena ismi>      | Arenanın 2. oyuncusunun başlangıç noktasını <br> bulunduğunuz lokasyon olarak ayarlar. | bduels.arena.admin

## Arena Kurulumu

1. ``/arena oluştur <arena ismi>`` komutunu kullanarak boş bir arena oluşturun.
2. ``/arena p1 <arena ismi>`` komutunu kullanarak 1. oyuncunun başlangıç noktasını belirleyin.
3. ``/arena p2 <arena ismi>`` komutunu kullanarak 2. oyuncunun başlangıç noktasını belirleyin.
4. Arena hazır duruma geldi. <br> ``arenas.yml`` dosyasından veya /arena bilgi <arena ismi> komutu ile verileri görebilirsiniz. <br> Eğer başlangıç noktalarını değiştirmek isterseniz, komutları tekrar kullanmanız yeterli.