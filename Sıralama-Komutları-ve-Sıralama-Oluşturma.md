## Sıralamalar

bDuels eklentisi, tuttuğu her istatistiğin, istediğiniz miktarda farklı sıralamasını oluşturabilir. Sıralamaların çalışması için MySQL kullanmanız gerekmektedir.

## Komutlar

| Komut      | Komut Açıklaması | Gereken Yetki
| ----------- | ----------- | -----------  |
| /leaderboard oluştur &lt;sıralama ismi>  | Girilen isimle boş bir sıralama oluşturur.                          | bduels.leaderboards.admin              
| /leaderboard sil &lt;sıralama ismi>      | Girilen isimde bir sıralama mevcut ise, o sıralamayı siler.         | bduels.leaderboards.admin
| /leaderboard yenile &lt;sıralama ismi>   | Girilen isimdeki sıralamayı yeniden sıralar.                        | bduels.leaderboards.admin
| /leaderboard hologram &lt;sıralama ismi> | Girilen isimdeki sıralamanın hologram lokasyonunu değiştirir.       | bduels.leaderboards.admin
| /leaderboard limit &lt;sıralama ismi> <limit>    | Girilen isimdeki sıralamanın sıralayacağı kişi limitini değiştirir. | bduels.leaderboards.admin
| /leaderboard &lt;veri - data> &lt;sıralama ismi> &lt;veri kısa ismi>        | Girilen isimdeki sıralamanın sıralayacağı veriyi değiştirir.        | bduels.leaderboards.admin
| /leaderboard <type - sıralamatürü> &lt;sıralama ismi> &lt;ters - düz> | Girilen sıralamanın nasıl sıralanması gerektiğini belirler. | bduels.leaderboards.admin

## Sıralama Oluşturma

1. ``/leaderboard oluştur <sıralama ismi>`` komutu ile boş bir sıralama oluşturun.
2. ``/leaderboard limit <sıralama ismi> <limit>`` komutu ile limiti belirleyin. Eğer kendiniz limit belirlemezseniz, limit 5 olucaktır.
3. ``/leaderboard veri <sıralama ismi> <veri kısa ismi>`` komutu ile sıralamanın veri türünü ayarlayın. Veri türlerini aşağıda bulabilirsiniz.
4. ``/leaderboard type <sıralama ismi> <ters | düz>`` komutu ile sıralamanın nasıl sıralanacağını belirleyin. Ters yazarsanız küçükten büyüğe, düz yazarsanız büyükten küçüğe sıralanacaktır.
5. ``/leaderboard yenile <sıralama ismi>`` komutu ile sıralamayı yenileyin.
6. ``/bduels save leaderboards`` komutu ile oluşturduğunuz sıralamayı kaybetmemek için kaydedin.
7. Sıralamanız hazır duruma geldi.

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