# Calculadora de IMC

Aplicativo de desktop em Python que calcula o Índice de Massa Corporal (IMC) a partir do peso e da altura informados, exibindo o resultado e a classificação correspondente.

## Funcionalidades

- Campos para peso em quilogramas (kg) e altura em metros (m)
- Cálculo do IMC pela fórmula `peso / altura²`
- Classificação do resultado em abaixo do peso, peso normal, sobrepeso ou obesidade, com cor indicativa
- Janela de resultado com o valor do IMC e a classificação
- Validação de campos vazios e de valores não numéricos, com mensagens de erro
- Botão para limpar os campos e o resultado
- Alternância entre modo claro e modo escuro
- Cálculo também pela tecla Enter

## Tecnologias

- Python 3
- Tkinter e ttk, biblioteca gráfica padrão do Python

Não há dependências externas para instalar. Em algumas distribuições Linux, o Tkinter pode precisar ser instalado separadamente (por exemplo, o pacote `python3-tk`).

## Como rodar

```bash
git clone https://github.com/Linderlly/calculator_IMC.git
cd calculator_IMC
python3 py.py
```

Informe o peso e a altura usando ponto como separador decimal (por exemplo, `1.70`) e clique em **Calcular IMC** ou pressione Enter.

---

Desenvolvido por [Linderlly Santana](https://github.com/Linderlly) — Engenheira de Software.
