# Soru 1:
[16,21,11,8,12,22] 
Yukarıdaki dizinin sort türüne göre aşamalarını yazınız.

1. Adım:    [16,21,11] ve [8,12,22] şeklinde 2 ye ayırdık.
2. Adım:    [16,21].[11] ve [8,12],[22] şeklinde tekrar ayırdık.
3. Adım:    [16],[21],[11] ve [8],[12],[22] şeklinde tek eleman kalacak şekilde ayırdık.

4. Adım:    Tekrar birleştirme birleştirme işlemi yaparken küçük olanı başa yazacağız. Bu doğrultuda dizimizin sıralaması aşağıdaki gibi olacaktır.
             [16,21][11] ve [8,12][22] sıralama da bir değişim şuanda yok çünkü kendi içinde şuana kadar sıralı

5. Adım:    [11,16,21] ve [8,12,22] şeklinde oldu burada 2 grupta ayırdığımız diziler grup içinde sıralandı.

6. Adım:    [8,11,12,16,21,22] olarak sıralanır.
---------------------------------------------------------
# Soru 2:Big-O gösterimini yazınız.
O(nlogn)

https://app.patika.dev/muratsari