# Hash Table Algorithm

Hash map er gagna gagnagrunnur sem útfærir associative array abstract data type
Uppbyggingin er gerð úr kortuðum _keys_ og _values_
Hash table notar hash function til að reikna _index_ inn í array af _buckets_ sem inniheldur _index_, sem svo er hægt að nota til að finna viðeigandi gildi.

Hash Table dæmi:

![hash table](https://upload.wikimedia.org/wikipedia/commons/thumb/7/7d/Hash_table_3_1_1_0_1_0_0_SP.svg/315px-Hash_table_3_1_1_0_1_0_0_SP.svg.png)

## Hash Table árekstrur

Ef tveir _keys_ hafa sama _index_ inni í _buckets_ eða _slots_ verður árekstur, til að laga það er hægt að með því að
hafa **seperate chaining** sem virkar með því að hafa einhvers konar lista yfir færslur sem hafa sama _index_ í _buckets_ til að einfalda að finna upplýsíngarnar sem er verið að leita af, með því að finna rétta _bucket_ sem finnst næstum strax og svo finna _value_ í þaða _bucket_.

Hash Table collision dæmi:

![Hash Collision](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d0/Hash_table_5_0_1_1_1_1_1_LL.svg/450px-Hash_table_5_0_1_1_1_1_1_LL.svg.png)


## Fullkomin Hash function

Ef er vitað hvað allir _keys_ eru er hægt að búa til Fullkomin hash function sem hefur einga árekstra. Sem endar með Hash Table sem uppýsingarnar finnast næstum strax því bara þarf að finna _key_.
