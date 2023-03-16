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
| /arena edge1 &lt;arena ismi>   | Arenanın 1. köşesini <br> bulunduğunuz lokasyon olarak ayarlar. | bduels.arena.admin
| /arena edge2 &lt;arena ismi>      | Arenanın 2. köşesini <br> bulunduğunuz lokasyon olarak ayarlar. | bduels.arena.admin

## Arena Kurulumu

1. ``/arena oluştur <arena ismi>`` komutunu kullanarak boş bir arena oluşturun.
2. ``/arena p1 <arena ismi>`` komutunu kullanarak 1. oyuncunun başlangıç noktasını belirleyin.
3. ``/arena p2 <arena ismi>`` komutunu kullanarak 2. oyuncunun başlangıç noktasını belirleyin.
4. ``/arena edge1 <arena ismi>`` komutunu kullanarak 1. köşeyi belirleyin. 
5. ``/arena edge2 <arena ismi>`` komutunu kullanarak 2. köşeyi belirleyin.<br>
Not: 2. köşe, 1. köşeden küçük olmalıdır. Örneğin:
<br>1. köşenin lokasyonu: ``"X: 129.133, Y: 121.200, Z: -89.364"`` ise
<br>2. köşenin lokasyonu ``"X: 98.325, Y: 100.000, Z: -60.978"`` olmalıdır.
6. Arena hazır duruma geldi. <br> ``arenas.yml`` dosyasından veya /arena bilgi <arena ismi> komutu ile verileri görebilirsiniz. <br> Eğer başlangıç noktalarını değiştirmek isterseniz, komutları tekrar kullanmanız yeterli.