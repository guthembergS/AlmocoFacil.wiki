Welcome to the AlmocoFacil wiki!

(09/09/2018)
Erro ao executar projeto com alimentação de banco com o dataSet.xml
Caused by: org.dbunit.dataset.NoSuchTableException: Prato

Correção realizada na Classe do DbUnitUtil, nome do Schema errado, estava sendo inserido o nome da conexão com o banco e não do próprio.

A cada mudança de nomenclatura referente as tabelas rodar os scripts:
DROP DATABASE almocofacil;
CREATE DATABASE almocofacil;