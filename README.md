# atividades-portas-logicas

# ATIVIDADE 01 — Qual é a lógica?

Uma porta automática possui dois requisitos:

- O usuário precisa estar **autenticado**.
- O usuário precisa ter **permissão de acesso**.

A porta só deve abrir quando **as duas condições forem verdadeiras**.

### Resolva:

**a)** Qual operação lógica representa esse comportamento?

**b)** Complete a tabela:

| Autenticado | Permissão | Porta |
| --- | --- | --- |
| 0 | 0 | ? |
| 0 | 1 | ? |
| 1 | 0 | ? |
| 1 | 1 | ? |

---

# ATIVIDADE 02 — O alarme

Uma sala possui dois sensores:

```
P = porta aberta
J = janela aberta
```

O alarme deve tocar quando **a porta OU a janela estiver aberta**.

### Resolva:

**a)** Qual operação lógica deve ser utilizada?

**b)** Complete:

| P | J | Alarme |
| --- | --- | --- |
| 0 | 0 | ? |
| 0 | 1 | ? |
| 1 | 0 | ? |
| 1 | 1 | ? |

---

# ATIVIDADE 03 — O sistema de iluminação

Um sistema automático controla uma lâmpada.

A lâmpada deve:

> **acender quando não houver iluminação suficiente.**
> 

Considere:

```
L = 1 → existe iluminação suficiente
L = 0 → não existe iluminação suficiente
```

### Resolva:

**a)** Quando a lâmpada deve estar ligada?

**b)** Quando deve estar desligada?

**c)** Qual operação lógica representa essa regra?

**d)** Complete:

| L | Lâmpada |
| --- | --- |
| 0 | ? |
| 1 | ? |

---

# ATIVIDADE 04 — Controle de acesso

Um sistema de segurança possui:

```
C = cartão válido
S = senha correta
B = sistema bloqueado
```

A porta deve abrir quando:

- o cartão for válido;
- a senha estiver correta;
- o sistema **não** estiver bloqueado.

### Resolva:

**a)** Escreva a expressão lógica da porta.

**b)** Quais portas lógicas são necessárias?

**c)** Complete:

| C | S | B | Porta |
| --- | --- | --- | --- |
| 0 | 0 | 0 | ? |
| 0 | 1 | 0 | ? |
| 1 | 0 | 0 | ? |
| 1 | 1 | 0 | ? |
| 1 | 1 | 1 | ? |

**d)** Escreva um `if` equivalente.

---

# ATIVIDADE 05 — Qual porta está escondida?

Observe a tabela:

| A | B | S |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### Desafio

**Qual porta lógica está sendo utilizada?**

Justifique sua resposta.

---

# ATIVIDADE 06 — Outra porta escondida

Observe:

| A | B | S |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### Desafio

**Qual porta lógica está sendo utilizada?**

Explique **qual característica da tabela fez você chegar à resposta**.

---

# ATIVIDADE 07 — Descubra a regra

Um sistema possui duas entradas:

```
A
B
```

E apresenta o seguinte comportamento:

| A | B | Saída |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Desafio

1. O que a saída parece estar fazendo?
2. Em qual situação ela fica ligada?
3. Qual porta lógica possui esse comportamento?
4. Dê um exemplo do mundo real em que essa lógica poderia ser utilizada.

---

# ATIVIDADE 08 — Sistema de emergência

Uma máquina possui:

```
I = botão iniciar
E = emergência acionada
A = operador autorizado
```

A máquina pode funcionar quando:

- o operador está autorizado;
- o botão iniciar foi pressionado;
- a emergência **não** está acionada.

### Resolva:

**a)** Escreva a expressão lógica.

**b)** Quais portas seriam necessárias?

**c)** A máquina funciona neste caso?

```
A = 1
I = 1
E = 0
```

**e)** E neste?

```
A = 1
I = 1
E = 1
```

Explique.

---

# ATIVIDADE 09 — Estacionamento

Um estacionamento possui duas formas de liberar a cancela:

- cartão válido;
- pagamento realizado.

O motorista pode utilizar **qualquer uma das duas opções**.

```
C = cartão válido
P = pagamento realizado
```

### Resolva:

**a)** Qual porta lógica representa a situação?

**b)** Monte a tabela-verdade.

**c)** Quando a cancela ficará fechada?

---

# ATIVIDADE 10 — Duas pessoas, uma decisão

Uma sala possui dois interruptores:

```
A = interruptor 1
B = interruptor 2
```

A lâmpada deve acender quando **exatamente um** dos interruptores estiver ligado.

### Pense:

O que deve acontecer quando:

```
A = 0   B = 0
```

```
A = 0   B = 1
```

```
A = 1   B = 0
```

```
A = 1   B = 1
```

### Desafio

**a)** Complete a tabela.

**b)** Qual porta lógica resolve o problema?

**c)** Por que uma OR comum não resolve?

---

# ATIVIDADE 11 — Máquina industrial

Você foi contratado para desenvolver a lógica de uma máquina.

A máquina possui:

```
A = operador autorizado
I = botão iniciar
P = proteção fechada
E = emergência acionada
```

A máquina só pode funcionar quando:

- operador autorizado;
- botão iniciar pressionado;
- proteção fechada;
- emergência não acionada.

### Desafio

**1.** Escreva a expressão lógica.

**2.** Quantas portas lógicas são necessárias?

**3.** A máquina funciona?

```
A = 1
I = 1
P = 1
E = 0
```

**4.** E agora?

```
A = 1
I = 1
P = 0
E = 0
```

**Explique o motivo.**

---

# ATIVIDADE 12 — Transformando lógica em código

Considere:

```
A = usuário autenticado
P = possui permissão
B = sistema bloqueado
```

A regra é:

> O acesso só é permitido quando o usuário estiver autenticado, possuir permissão e o sistema não estiver bloqueado.
> 

### Desafio

**a)** Escreva a expressão lógica.

**b)** Quais portas lógicas aparecem?

**c)** Transforme a lógica em Java:

```java
if (__________________________) {
    System.out.println("Acesso permitido");
}
```

---

# ATIVIDADE 13 — O desafio do projetista

Você recebeu o seguinte requisito:

> "Um sistema de segurança deve ativar a sirene quando estiver armado e qualquer uma das duas entradas de segurança for violada."
> 

Existem:

```
A = sistema armado
P = porta violada
J = janela violada
```

### Seu trabalho

Determine:

**1.** Qual é a lógica do sistema?

**2.** Quais portas lógicas você precisa?

**3.** Monte a tabela-verdade.

**4.** Escreva a expressão lógica.

**5.** Transforme a expressão em código.

---

# ATIVIDADE 14 — Você consegue descobrir?

Observe o circuito:

```
       ┌───────┐
A ─────┤       │
       │   ?   ├──── S
B ─────┤       │
       └───────┘
```

Você não sabe qual é a porta.

Foram realizados quatro testes:

| A | B | S |
| --- | --- | --- |
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Desafio

**Qual porta está escondida?**

Não vale consultar a tabela das portas.

**Descubra pelo comportamento.**

---

# ATIVIDADE 15 — Problema final

## Controle de uma sala de servidores

Uma sala possui:

```
T = temperatura acima do limite
F = fumaça detectada
P = porta aberta
```

O sistema deve:

### Ventilação

Ligar quando:

> a temperatura estiver acima do limite.
> 

### Alarme

Disparar quando:

> houver fumaça **OU** a porta estiver aberta.
> 

### Alarme crítico

Disparar quando:

> houver fumaça **E** a temperatura estiver acima do limite.
> 

---

### DESAFIO

Para cada sistema:

**a)** Qual porta lógica deve ser utilizada?

**b)** Escreva a expressão.

**c)** Monte a tabela-verdade.

**d)** Desenhe o circuito.

**e)** Explique por que escolheu essa lógica.

---

## Desafio extra — sem falar "AND", "OR" ou "NOT"

Essa eu usaria como **última atividade da aula**.

Entregue apenas:

> Uma máquina possui um botão de partida, um sensor de segurança e um botão de emergência.
> 
> 
> A máquina deve funcionar somente quando o operador apertar o botão de partida, a proteção estiver fechada e a emergência não estiver acionada.
> 

### Sua missão:

**1. Identifique todas as condições.**

**2. Diga quais precisam ser verdadeiras.**

**3. Diga qual precisa ser falsa.**

**4. Transforme o texto em uma expressão lógica.**

**5. Escreva o equivalente em Java.**

---
