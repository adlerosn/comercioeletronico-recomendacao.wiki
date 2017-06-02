Para acomodar o [dataset MovieLens](https://grouplens.org/datasets/movielens/) de 20 milhões de avaliações de filmes, modelamos um banco relacional para armazenar as informações contidas no CSV e consultá-las de maneira mais flexível. O modelo lógico é:

![modelo lógico da persistência](https://raw.githubusercontent.com/adlerosn/comercioeletronico-recomendacao/master/wiki-images/Screenshot_2017-05-31_00-57-47.png)

Após alimentado com os dados do dataset de 20 milhões de avaliações, o banco de dados SQLite ocupa 1.3 GB em disco e o PHPLiteAdmin apresenta as seguintes estatísticas a respeito da base em questão:

![estatísticas de povoamento da base de dados](https://raw.githubusercontent.com/adlerosn/comercioeletronico-recomendacao/master/wiki-images/Screenshot_2017-05-31_00-54-45.png)