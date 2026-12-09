# Agua-em-p-
Faça agua em pó (minha primeira coisa feita na programação)


    import time
    inventario = ["agua", "tigela", "faca", "colher"]
    locais = ["balcao", "geladeira", "sofa"]
    geladeira = ["freezer da geladeira", "parte normal da geladeira que nao sei o nome"]
    nome = input("Digite seu nome: ")

    inicio = input(f"Olá {nome}, vamos começar a fabricação de agua em pó? ")

    if inicio == "sim":
	print("Então vamos começar!")

	escolha = input(f"{nome} escolha um item do seu inventario para começar a fabricaçao {inventario}: ")
	if escolha == "tigela":
		print("Item correto!")
		inventario.remove("tigela")
	else:
		print("Item errado, mais sorte na proxima")


	colocar = input(f"Agora onde devemos colocar a tigela? locais disponives: {locais} ")
	if colocar == "balcao":
		print("Voce colocou a tigela no balcao!")
		locais.remove("balcao")
	else:
		print("O que vc esperava colocando a tigela ai?")
	
	encher = input(f"Escolha um item para encher a tigela {inventario}: ")
	if encher == "agua":
		print("Voce encheu a tigela de agua!")
		inventario.remove("agua")
	else:
		print("Voce e burro ou so se faz?")
		
	congelar = input(f"Agora, coloque a tigela com agua dentro de algum lugar {locais}:")
	if congelar == "geladeira":
		print("Voce abriu a geladeira, parabens!")
	else:
		print("Voce molhou o sofa, parabens!")
	
	congelar2 = input(f"Coloque a tigela com com agua dentro de alguma parte da geladeira para congelar {geladeira}; ")
	if congelar2 == "freezer da geladeira":
		print("Parabens, voce colocou a tigela com agua dentro do freezer, agora espere 10 segundos para congelar")
		for segundos in range(10, 0, -1):
        	 print(f"Faltam {segundos} segundos...")
        	 time.sleep(1)
        	 
        	 print("A água congelou!")
	else:
		print("PQP	MANO, acabou ate a criatividade pra burrice")
	
	locais.append("balcao")
	locais.remove("geladeira")
	
	colocar2 = input(f"Coloque a tigela com agua em algum lugar {locais}: ")
	if colocar2 == "balcao":
		print("Voce colocou a tigela com agua comgelada em cima do balcao!")
	else:
		print("Ehh... tabom ne")
	
	#nao aguento mais
	
	raspar = input(f"Agora devemos raspar o gelo, qual item devera ser usado para isso {inventario}? ")
	if raspar == "faca":
		print("Parabens, voce fez agua em po!")
		
		print("Fim de jogo, parabens!")
	else:
		print("Como?")
	
	
	
else:
	
