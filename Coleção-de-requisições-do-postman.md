Utilize essa coleção do [postman](https://www.postman.com/downloads/) para testar as requisições.

[estudos-kafka.postman_collection.json](https://github.com/DRodrigues17/kafka/files/14565597/estudos-kafka.postman_collection.json)

```json
{
	"info": {
		"_postman_id": "d763ab1d-83c9-4628-a8b4-ac1f85e069ed",
		"name": "estudos-kafka",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "19878794"
	},
	"item": [
		{
			"name": "localhost:8017/producer?mensagem=\"primeira mensagem enviada via producer\"",
			"request": {
				"method": "POST",
				"header": [],
				"url": {
					"raw": "localhost:8017/producer?mensagem=mensagem para testar o listener",
					"host": [
						"localhost"
					],
					"port": "8017",
					"path": [
						"producer"
					],
					"query": [
						{
							"key": "mensagem",
							"value": "mensagem para testar o listener"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "localhost:8217/producer/jogos",
			"request": {
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\r\n \"id\": 1,\r\n \"nome\" : \"God hand\",\r\n \"empresaResponsavel\" : \"Clover Studio\",\r\n \"quantidadeEstoque\" : 50  \r\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "localhost:8217/producer/jogos",
					"host": [
						"localhost"
					],
					"port": "8217",
					"path": [
						"producer",
						"jogos"
					]
				}
			},
			"response": []
		},
		{
			"name": "localhost:8217/producer/perifericos",
			"request": {
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\r\n \"id\": 1,\r\n \"nome\" : \"monitor\",\r\n \"numeroSerie\" : 123456,\r\n \"quantidadeEstoque\" : 50\r\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "localhost:8217/producer/perifericos",
					"host": [
						"localhost"
					],
					"port": "8217",
					"path": [
						"producer",
						"perifericos"
					]
				}
			},
			"response": []
		}
	]
}
```