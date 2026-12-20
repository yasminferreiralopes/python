# python
Tentando criar própria ia do zero sem entender nada de programação 
ainda to testando os comando e aprendendo a programar junto 



# Aula 01 - Introdução à Programação




# __-nome, idade e ano de nascimento-__




nome = input("Digite seu nome: ")
print(f"Olá, {nome}!")
idade = int(input("Digite sua idade: "))
print(f"Você tem {idade} anos.")
ano_atual = 2026
nascimento = ano_atual - idade
print(f"Você nasceu em {nascimento}.")
if idade >= 18:
    print("Você é maior de idade.")
else:
    print("Você é menor de idade.")




# ____________-login-_______________________
usuario = input("nome de usuário: ")
if usuario == "admin":
    tentativas = 3
senha_correta = "1234"
while tentativas < 5:
    senha = input("Digite a senha: ")
    if senha == senha_correta:
        print("Acesso permitido!")
        break
    else:
        tentativas -= 1
        print(f"Senha incorreta. Você tem {tentativas} tentativas restantes.")
else:
    print("Acesso negado.")




# _________-contador-____________
numero = 0




while numero <= 5:
    print(numero)
    numero += 1
print("Fim do programa.")




numero = 10


while numero >= 0:
    print(numero)
    numero -= 1
print("Fim do programa.")




for i in range(-1, 21):
    if i % 2 == 0:
        print(i)




