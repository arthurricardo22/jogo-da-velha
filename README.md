# jogo-da-velha
# Jogo da velha 3x3 - Verificação de vitórias

def verificar_vitoria(tabuleiro):
    # Verificar linhas (horizontal)
    for i in range(3):
        if tabuleiro[i][0] == tabuleiro[i][1] == tabuleiro[i][2] != "":
            return f"Vitória na linha {i + 1} por {tabuleiro[i][0]}"

    # Verificar colunas (vertical)
    for j in range(3):
        if tabuleiro[0][j] == tabuleiro[1][j] == tabuleiro[2][j] != "":
            return f"Vitória na coluna {j + 1} por {tabuleiro[0][j]}"

    # Verificar diagonal principal (i == j)
    if tabuleiro[0][0] == tabuleiro[1][1] == tabuleiro[2][2] != "":
        return f"Vitória na diagonal principal por {tabuleiro[0][0]}"

    # Verificar diagonal secundária (i + j == 2)
    if tabuleiro[0][2] == tabuleiro[1][1] == tabuleiro[2][0] != "":
        return f"Vitória na diagonal secundária por {tabuleiro[0][2]}"

    return "Sem vencedor ainda."

# Exemplo de uso
tabuleiro = [
    ["X", "O", "X"],
    ["O", "X", "O"],
    ["",  "",  "X"]
]

resultado = verificar_vitoria(tabuleiro)
print(resultado)
