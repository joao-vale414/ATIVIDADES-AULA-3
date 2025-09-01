# ATIVIDADES-AULA-3
atividade 1: 
print("====================")
print("? QUANTAS LÂMPADAS ?")
print("====================")

while True: # Nome do Usuário
 nome = input("[Nome]: ") 
 if nome.replace(" ","").isalpha():
  nome = nome.title()
  break 
 else:
  print("Apenas letras! Digite de novo, por favor.")

while True: # Medidas do Cômodo
 print("[Informe as medidas do cômodo (metros)]")
 entrada1 = input("Comprimento: ")
 entrada2 = input("Largura: ")
 entrada3 = input("Altura: ")
 try:
  comp = float(entrada1) 
  larg = float(entrada2) 
  alt = float(entrada3)
  break 
 except:
  print("ERROR! INFORME UM VALOR VÁLIDO") 

while True: # Potência em Watts
 entrada4 = input("Informe a potência por bocal (watts): ")
 try:
  watts = float(entrada4)
  break
 except:
  print("ERROR! INFORME UM VALOR VÁLIDO")

area = (2 * (comp * alt)) + (2* (larg * alt)) # Área em m² 
bocal = area / 3 # Quantidade de bocais 
pot_tot = bocal * 9 # Se são 3W por m² e 1 bocal a cada 3 m² o total de W por bocal é 9W
arredondado1 = round(bocal)
arredondado2 = round(pot_tot)
print(f"Senhor(ª) {nome}, a área do comôdo é {area:.1f} m² e serão necessários {arredondado1} bocais.")
print(f"A potência das lâmpadas escolhidas é {watts:.0f}W e a potência total necessária é {arredondado2}W.")

atividade 2: 
print("============================")
print("    (: REFORMA FÁCIL :)     ")
print("PREENCHA O FORMÚLARIO ABAIXO")
print("============================")

while True: # Nome do Usuário
 nome = input("[Nome]: ") 
 if nome.replace(" ","").isalpha():
   nome = nome.title()
   break 
 else:
  print("Apenas letras! Digite de novo, por favor.")

while True: # Medidas do Cômodo 
 print("[Informe as medidas do cômodo (metros)]")
 entrada1 = input("Comprimento: ")
 entrada2 = input("Largura: ")
 entrada3 = input("Altura: ")
 try:
  comp = float(entrada1) 
  larg = float(entrada2) 
  alt = float(entrada3)
  break 
 except:
  print("ERROR! INFORME UM VALOR VÁLIDO") 

area = (2 * (comp * alt)) + (2* (larg * alt)) # Área em m² 
caixas = area / 1.5 # Quantidade de caixas utilizadas a cada 1,5 m²
print(f"Senhor(a) {nome}, com as medidas escolhidas calculamos que a área do comôdo é {area:.2f} m².")
print(f"Sendo necessária {caixas:.0f} caixas para revestir todas as paredes.")

atividade 3: 
print("===================================")
print("FORMULÁRIO DE MANUTENÇÃO DO VEÍCULO")
print("===================================")

while True: # Nome do Usuário
 nome = input("[Nome]: ") 
 if nome.replace(" ","").isalpha():
  nome = nome.title()
  break 
 else:
  print("Apenas letras! Digite de novo, por favor.")

while True: # Marcação Diária Odômetro
 entrada1 = input("[Marcação Odômetro DIA (km)]: ")
 entrada2 = input("[Marcação Odômetro NOITE (km)]: ")
 try:
  dia = float(entrada1)
  noite = float (entrada2)
  break
 except:
  print("!!INFORME UM VALOR VÁLIDO!!") 

while True: # Combustível Consumido
 entrada3 = input("[Combustível diário consumido (L)]: ")
 try:
  comb = float(entrada3)
  break
 except:
  print("!!INFORME UM VALOR VÁLIDO!!")

while True: # Lucro Diário
 entrada4 = input("[Lucro Diário (R$)]: ")
 try:
  lcr = float(entrada4)
  break
 except:
   print("!!INFORME UM VALOR VÁLIDO!!")

odo = (noite - dia) # Km rodados no dia
mediaconsumo = (odo / comb) # Km/L 
gasto = (mediaconsumo * 4.87) # Gasto do dia com combustível
lcrd = (lcr - gasto) # Lucro do dia

print(f"Senhor(a) {nome} seu carro tem uma média de consumo de {mediaconsumo:.2f} Km/L.")
print(f"Seu gasto com combustível no dia foi R$ {gasto:.2f}.")
print(f"E seu lucro diário foi R$ {lcrd:.2f}")

atividade 4: 
print("=======================")
print(" PREENCHA O FORMULÁRIO ")
print("=======================")

while True:
 nome = input("[Nome]: ")
 if nome.replace(" ","").isalpha():
   nome = nome.title()
   break 
 else:
  print("Apenas letras! Digite de novo, por favor.")

while True:
 try:
  op = input("Você fez a avaliação optativa (S/N)? ").strip().upper()
  if op == "S":
    n1 = float(input("[Informe a nota da 1º avaliação]: "))
    n2 = float(input("[Informe a nota da 2º avaliação]: "))
    n3 = float(input("[Avaliação Optativa]: "))
    if n3 > n2 and n3 < n1:
     media = (n1 + n3) / 2
    elif n3 > n1 and n3 < n2:
     media = (n2 + n3) / 2
    elif n3 < n1 and n3 < n2:
     media = (n1 + n2) / 2
  elif op == "N":
    n1 = float(input("[Informe a nota da 1º avaliação]: "))
    n2 = float(input("[Informe a nota da 2º avaliação]: "))  
    media = (n1 + n2) / 2
  break 
 except:
  print("Digite uma opção válida!") 

if media >= 6:
 print(f"Parabéns {nome} com média {media:.2f} você foi APROVADO!!")
elif media < 3:
 print(f"Infelizmente {nome}, sua média foi {media:.2f} e você está REPROVADO!!")
elif media >= 3 and media < 6:
 print(f"Quase lá {nome}, sua média foi {media:.2f} você está de RECUPERAÇÃO!!")
print("=======================")
print(" PREENCHA O FORMULÁRIO ")
print("=======================")

while True:
 nome = input("[Nome]: ")
 if nome.replace(" ","").isalpha():
   nome = nome.title()
   break 
 else:
  print("Apenas letras! Digite de novo, por favor.")

while True:
 try:
  op = input("Você fez a avaliação optativa (S/N)? ").strip().upper()
  if op == "S":
    n1 = float(input("[Informe a nota da 1º avaliação]: "))
    n2 = float(input("[Informe a nota da 2º avaliação]: "))
    n3 = float(input("[Avaliação Optativa]: "))
    if n3 > n2 and n3 < n1:
     media = (n1 + n3) / 2
    elif n3 > n1 and n3 < n2:
     media = (n2 + n3) / 2
    elif n3 < n1 and n3 < n2:
     media = (n1 + n2) / 2
  elif op == "N":
    n1 = float(input("[Informe a nota da 1º avaliação]: "))
    n2 = float(input("[Informe a nota da 2º avaliação]: "))  
    media = (n1 + n2) / 2
  break 
 except:
  print("Digite uma opção válida!") 

if media >= 6:
 print(f"Parabéns {nome} com média {media:.2f} você foi APROVADO!!")
elif media < 3:
 print(f"Infelizmente {nome}, sua média foi {media:.2f} e você está REPROVADO!!")
elif media >= 3 and media < 6:
 print(f"Quase lá {nome}, sua média foi {media:.2f} você está de RECUPERAÇÃO!!")

 atividade 5: 
 print("======================")
print("?POSITIVO OU NEGATIVO?")
print("======================")

while True:
 n = input("[Informe seu número]: ")
 try:
  n1 = int(n)
  if n1 >= 0: 
   print(f"{n} é um número positivo.")
  elif n1 < 0:
   print(f"{n} é um número negativo.")
   break
 except:
  print("Valor Inválido(ERROR)")
 
