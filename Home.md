Exemplo de insert:

{
 "Nome": "Bolo de Laranja",
 "HoraPreparo": 0,
 "MinutoPreparo": 45,
 "Rendimento": 10,
 "Ingredientes": [
 	{"Descricao": "suco de 2 laranjas"}, 
 	{"Descricao": "2 xícaras (chá) de açúcar"}, 
 	{"Descricao": "4 ovos"}, 
 	{"Descricao": "1 xícara (chá) de óleo"}, 
 	{"Descricao": "2 xícaras (chá) de farinha de trigo"}, 
 	{"Descricao": "1 colher (sopa) de fermento"}],
 "ModosPreparo": [
 	{"Descricao": "Bata no liquidificador os ovos, o açúcar, o óleo, o suco e a casca da laranja"}, 
 	{"Descricao": "Passe para uma tigela e acrescente a farinha de trigo e o fermento"}, 
 	{"Descricao": "Leve para assar em uma forma com furo central, untada e enfarinhada, por mais ou menos 30 minutos"}, 
 	{"Descricao": "Desenforme o bolo e molhe com suco de laranja"}]
}

----------------------------------------------------------------------------------------------------------------------
Exemplo retorno de consulta:

[
    {
        "id": 1,
        "nome": "Bolo de Laranja",
        "horaPreparo": 0,
        "minutoPreparo": 45,
        "rendimento": 10,
        "ingredientes": [
            {
                "id": 1,
                "descricao": "suco de 2 laranjas"
            },
            {
                "id": 2,
                "descricao": "2 xícaras (chá) de açúcar"
            },
            {
                "id": 3,
                "descricao": "4 ovos"
            },
            {
                "id": 4,
                "descricao": "1 xícara (chá) de óleo"
            },
            {
                "id": 5,
                "descricao": "2 xícaras (chá) de farinha de trigo"
            },
            {
                "id": 6,
                "descricao": "1 colher (sopa) de fermento"
            }
        ],
        "modosPreparo": [
            {
                "id": 1,
                "descricao": "Bata no liquidificador os ovos, o açúcar, o óleo, o suco e a casca da laranja"
            },
            {
                "id": 2,
                "descricao": "Passe para uma tigela e acrescente a farinha de trigo e o fermento"
            },
            {
                "id": 3,
                "descricao": "Leve para assar em uma forma com furo central, untada e enfarinhada, por mais ou menos 30 minutos"
            },
            {
                "id": 4,
                "descricao": "Desenforme o bolo e molhe com suco de laranja"
            }
        ]
    }
]


