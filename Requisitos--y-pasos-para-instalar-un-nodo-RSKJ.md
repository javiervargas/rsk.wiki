##
Requisitos, pasos y notas sobre la instalación de un nodo RSKj.

1.  Instalar Java 8
2.  Descargar el fichero <a href="https://github.com/rsksmart/rskj/releases/download/BAMBOO-0.4.2/rskj-core-0.4.2-BAMBOO-all.jar">rskj-core-0.4.2-BAMBOO-all.jar</a>
3.  Generar los claves e identificadores del nodo así:
`
<br>
{<br>
 root@nlp:/home/rsksmart# java -cp rsk—core-O.4.2-BAMBO—all.jar co.rsk.GenNodeKeyId<br>
"privateXey": "369lfaddS2ecccqc94ocfl9fc964a7fodc9d2b2daelS3eaqccfb59",<br>
"publicKey": "0406e4abl25i44c96026I8fbc4badOlB39bildedB9ccS9f466b3baeSlf3ZOd9edfeef7SS3fa6Zef4Bbb4f44e4O6dlSci",<br>
"publicKeyCompressed": "O3O6e4ablZ5i44c96O2lO7e2cdbfOe64SfbclbadOlB3SbildedB9cC59f466b3baa",<br>
"address": "4652c1266d5a22cc7c49c73f66d526709lc",<br>
"nodeId": "06e4ab1254c96027eZcdbfOe648fbe4badOl839bed89ccS9fl66b3beaßlf3ZOd9edfS8f78S3ta6Zef4Sbb4f44e4O6dlSc600SS",<br>
}<br>
rootenlp:/home/rsksmart# vi mainnet.conf<br>
`
