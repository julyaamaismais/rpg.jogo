import random
import time

def criar_personagem():
    print("=== 🏰 A MASMORRA SOMBRIA 🏰 ===")
    nome = input("Digite o nome do seu herói: ")
    
    print("\nEscolha sua classe:")
    print("1 - Guerreiro (HP: 130 | Ataque: 16 | Crítico: 10%)")
    print("2 - Mago      (HP: 90  | Ataque: 26 | Crítico: 15%)")
    print("3 - Ladino    (HP: 110 | Ataque: 19 | Crítico: 40%)")
    
    while True:
        escolha = input("Opção (1/2/3): ")
        if escolha == "1":
            return {"nome": nome, "classe": "Guerreiro", "nivel": 1, "xp": 0, "xp_prox": 50, "hp": 130, "hp_max": 130, "ataque": 16, "critico": 0.1, "pocoes": 3, "ouro": 10}
        elif escolha == "2":
            return {"nome": nome, "classe": "Mago", "nivel": 1, "xp": 0, "xp_prox": 50, "hp": 90, "hp_max": 90, "ataque": 26, "critico": 0.15, "pocoes": 3, "ouro": 10}
        elif escolha == "3":
            return {"nome": nome, "classe": "Ladino", "nivel": 1, "xp": 0, "xp_prox": 50, "hp": 110, "hp_max": 110, "ataque": 19, "critico": 0.4, "pocoes": 3, "ouro": 10}
        else:
            print("Opção inválida. Digite 1, 2 ou 3.")

def ganhar_xp(jogador, quantidade):
    jogador["xp"] += quantidade
    print(f"✨ Você ganhou {quantidade} de XP!")
    
    if jogador["xp"] >= jogador["xp_prox"]:
        jogador["nivel"] += 1
        jogador["xp"] -= jogador["xp_prox"]
        jogador["xp_prox"] = int(jogador["xp_prox"] * 1.5)
        jogador["hp_max"] += 20
        jogador["hp"] = jogador["hp_max"]
        jogador["ataque"] += 5
        print(f"\n🆙 LEVEL UP! Você alcançou o Nível {jogador['nivel']}!")
        print("❤️ Vida máxima aumentada e totalmente restaurada! ⚔️ Ataque +5!")

def calcular_dano(ataque_base, chance_critico=0.0):
    dano = max(1, ataque_base + random.randint(-3, 4))
    if random.random() < chance_critico:
        print("💥 GOLPE CRÍTICO!")
        return dano * 2
    return dano

def batalha(jogador, inimigo, is_boss=False):
    print(f"\n⚔️ Um {inimigo['nome']} bloqueia seu caminho! ⚔️")
    time.sleep(1)

    while jogador["hp"] > 0 and inimigo["hp"] > 0:
        print("\n" + "-"*35)
        print(f"{jogador['nome']} (Nv.{jogador['nivel']}) | HP: {jogador['hp']}/{jogador['hp_max']} | Poções: {jogador['pocoes']}")
        print(f"{inimigo['nome']} | HP: {inimigo['hp']}")
        print("-"*35)

        print("1 - Atacar | 2 - Usar Poção (+40 HP) | 3 - Fugir")
        acao = input("Ação: ")

        if acao == "1":
            dano = calcular_dano(jogador["ataque"], jogador["critico"])
            inimigo["hp"] -= dano
            print(f"🗡️ Você causou {dano} de dano no {inimigo['nome']}!")
        elif acao == "2":
            if jogador["pocoes"] > 0:
                jogador["hp"] = min(jogador["hp_max"], jogador["hp"] + 40)
                jogador["pocoes"] -= 1
                print("🧪 Você usou uma poção e recuperou 40 de HP!")
            else:
                print("❌ Sem poções! Você perdeu o turno.")
        elif acao == "3":
            if is_boss:
                print("🚫 Você não pode fugir do Chefe Final!")
            elif random.random() < 0.5:
                print("🏃 Você escapou de volta para o corredor!")
                return "fugiu"
            else:
                print("🚫 Falha ao fugir!")
        else:
            print("Comando inválido! Perdeu a vez.")

        time.sleep(0.8)

        if inimigo["hp"] <= 0:
            print(f"\n🎉 Você derrotou {inimigo['nome']}!")
            jogador["ouro"] += inimigo["ouro"]
            print(f"💰 Você saqueou {inimigo['ouro']} moedas de ouro!")
            ganhar_xp(jogador, inimigo["xp"])
            return "vitoria"

        print(f"\nTurno de {inimigo['nome']}...")
        time.sleep(0.8)
        dano_inimigo = calcular_dano(inimigo["ataque"])
        jogador["hp"] -= dano_inimigo
        print(f"🩸 Você sofreu {dano_inimigo} de dano!")
        time.sleep(0.8)

    return "derrota"

def mercador(jogador):
    print("\n🧙‍♂️ Você encontrou um Mercador Misterioso nas sombras!")
    while True:
        print(f"\nSeu Ouro: {jogador['ouro']} 💰 | HP: {jogador['hp']}/{jogador['hp_max']} | Poções: {jogador['pocoes']}")
        print("1 - Comprar Poção de Cura (15 Ouro)")
        print("2 - Afiar Arma (+4 Ataque) (30 Ouro)")
        print("3 - Sair da loja")
        escolha = input("O que deseja? ")

        if escolha == "1":
            if jogador["ouro"] >= 15:
                jogador["ouro"] -= 15
                jogador["pocoes"] += 1
                print("🧪 Poção comprada!")
            else:
                print("❌ Ouro insuficiente!")
        elif escolha == "2":
            if jogador["ouro"] >= 30:
                jogador["ouro"] -= 30
                jogador["ataque"] += 4
                print("⚔️ Sua arma está mais letal! (+4 Ataque)")
            else:
                print("❌ Ouro insuficiente!")
        elif escolha == "3":
            print("👋 O mercador desaparece na névoa...")
            break
        else:
            print("Opção inválida.")

def jogar():
    jogador = criar_personagem()
    sala_atual = 1
    sala_chefe = 10

    inimigos_comuns = [
        {"nome": "Rato Gigante", "hp": 50, "ataque": 10, "xp": 20, "ouro": 8},
        {"nome": "Goblin Ladrão", "hp": 75, "ataque": 14, "xp": 35, "ouro": 15},
        {"nome": "Esqueleto", "hp": 95, "ataque": 17, "xp": 45, "ouro": 20},
        {"nome": "Cavaleiro Caído", "hp": 120, "ataque": 21, "xp": 65, "ouro": 30}
    ]

    print(f"\n📜 OBJETIVO: Sobreviva até a Sala {sala_chefe} e derrote o Dragão Ancião!")

    while jogador["hp"] > 0 and sala_atual <= sala_chefe:
        print("\n" + "="*40)
        print(f"📍 SALA {sala_atual} DE {sala_chefe}")
        print(f"Status: HP {jogador['hp']}/{jogador['hp_max']} | Nível {jogador['nivel']} | Ouro: {jogador['ouro']} | Poções: {jogador['pocoes']}")
        print("="*40)

        if sala_atual == sala_chefe:
            print("🔥 A temperatura sobe drasticamente... Você chegou ao covil final!")
            chefe = {"nome": "Dragão Ancião Ignis", "hp": 250, "ataque": 30, "xp": 500, "ouro": 1000}
            resultado = batalha(jogador, chefe, is_boss=True)
            if resultado == "vitoria":
                print(f"\n🏆 PARABÉNS, {jogador['nome'].upper()}! Você venceu o jogo e libertou o reino!")
            break

        input("Pressione ENTER para abrir a próxima porta...")
        evento = random.choices(["inimigo", "bau", "mercador", "vazia"], weights=[55, 20, 15, 10])[0]

        if evento == "inimigo":
            # Escolhe um inimigo proporcional ao avanço na masmorra
            indice_max = min(len(inimigos_comuns) - 1, sala_atual // 2)
            monstro = inimigos_comuns[random.randint(0, indice_max)].copy()
            resultado = batalha(jogador, monstro)
            if resultado == "vitoria":
                sala_atual += 1
        elif evento == "bau":
            ouro_encontrado = random.randint(15, 35)
            jogador["ouro"] += ouro_encontrado
            print(f"\n📦 Você encontrou um baú esquecido com {ouro_encontrado} moedas de ouro!")
            sala_atual += 1
        elif evento == "mercador":
            mercador(jogador)
            sala_atual += 1
        else:
            print("\n🕯️ A sala está vazia e silenciosa. Você aproveita para descansar (+15 HP).")
            jogador["hp"] = min(jogador["hp_max"], jogador["hp"] + 15)
            sala_atual += 1

    if jogador["hp"] <= 0:
        print(f"\n💀 GAME OVER! Você tombou na Sala {sala_atual}.")

if __name__ == "__main__":
    jogar()