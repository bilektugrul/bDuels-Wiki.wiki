## Sıralamalar

bDuels eklentisi, tuttuğu her istatistiğin, istediğiniz miktarda farklı sıralamasını oluşturabilir. Sıralamaların çalışması için MySQL kullanmanız gerekmektedir.

## Komutlar

| Komut      | Komut Açıklaması | Gereken Yetki
| ----------- | ----------- | -----------  |
| /leaderboard oluştur &lt;sıralama ID'si>  | Girilen ID'de boş bir sıralama oluşturur.                          | bduels.leaderboards.admin              
| /leaderboard sil &lt;sıralama ID'si>      | Girilen ID'de bir sıralama mevcut ise, o sıralamayı siler.         | bduels.leaderboards.admin
| /leaderboard isim &lt;sıralama ID'si> <yeni sıralama ismi>      | Girilen ID'de bir sıralama mevcut ise, o sıralamanın ismi girilen isimle değiştirir.         | bduels.leaderboards.admin
| /leaderboard yenile &lt;sıralama ID'si>   | Girilen ID'deki sıralamayı yeniden sıralar.                        | bduels.leaderboards.admin
| /leaderboard hologram &lt;sıralama ID'si> | Girilen ID'deki sıralamanın hologram lokasyonunu değiştirir.       | bduels.leaderboards.admin
| /leaderboard limit &lt;sıralama ID'si> <limit>    | Girilen ID'deki sıralamanın sıralayacağı kişi limitini değiştirir. | bduels.leaderboards.admin
| /leaderboard &lt;veri - data> &lt;sıralama ID'si> &lt;veri kısa ismi>        | Girilen ID'deki sıralamanın sıralayacağı veriyi değiştirir.        | bduels.leaderboards.admin
| /leaderboard <type - sıralamatürü> &lt;sıralama ID'si> &lt;ters - düz> | Girilen ID'deki sıralamanın nasıl sıralanması gerektiğini belirler. | bduels.leaderboards.admin

## Sıralama Oluşturma

1. ``/leaderboard oluştur <sıralama ID'si>`` komutu ile boş bir sıralama oluşturun.
2. ``/leaderboard isim <sıralama ID'si> <yeni sıralama ismi>`` komutu ile sıralamanıza isim verin.
3. ``/leaderboard limit <sıralama ID'si> <limit>`` komutu ile limiti belirleyin. Eğer kendiniz limit belirlemezseniz, limit 5 olucaktır.
4. ``/leaderboard veri <sıralama ID'si> <veri kısa ismi>`` komutu ile sıralamanın veri türünü ayarlayın. Veri türlerini aşağıda bulabilirsiniz.
5. ``/leaderboard type <sıralama ID'si> <ters | düz>`` komutu ile sıralamanın nasıl sıralanacağını belirleyin. Ters yazarsanız küçükten büyüğe, düz yazarsanız büyükten küçüğe sıralanacaktır.
6. ``/leaderboard yenile <sıralama ID'si>`` komutu ile sıralamayı yenileyin.
7. ``/bduels save leaderboards`` komutu ile oluşturduğunuz sıralamayı kaybetmemek için kaydedin.
8. Sıralamanız hazır duruma geldi.
9. Sıralamanızın tüm bilgilerini rahatça görmek için ``leaderboards.yml`` dosyasını kontrol edebilirsiniz.

Yukarıdaki aşamalardan herhangi birini (limit hariç) atlarsanız, sıralamanız çalışmaz.

## Veri Türleri
| Veri ID'si      | Veri Açıklaması | Veri Kısa İsmi
| ----------- | ----------- | -----------  |
| TOTAL_MATCHES      | Oyuncunun oynadığı tüm maçların sayısını tutar.  | matches
| WINS               | Oyuncunun kazanma sayısını tutar.                | win
| LOSES              | Oyuncunun kaybetme sayısını tutar.               | lose
| WIN_STREAK         | Oyuncunun kazanma kombosunu tutar.               | streak
| TOTAL_EARNED_MONEY | Oyuncunun toplam kazandığı parayı tutar.         | money
| TOTAL_LOST_MONEY   | Oyuncunun toplam kaybettiği parayı tutar.        | lost_money
| TOTAL_EARNED_ITEM  | Oyuncunun toplam kazandığı eşya sayısını tutar.  | item
| TOTAL_LOST_ITEM    | Oyuncunun toplam kaybettiği eşya sayısını tutar. | lost_item