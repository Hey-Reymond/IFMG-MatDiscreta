# 🔗 Matemática Discreta - Propriedades e Fechos de Relações

![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![C](https://img.shields.io/badge/linguagem-C-blue)
![Licença](https://img.shields.io/badge/licença-MIT-green)

> Trabalho prático da disciplina de **Matemática Discreta** do IFMG - Campus Formiga.

---

## 📖 Sobre

Programa em C que lê uma relação binária (matriz de adjacência) de um arquivo e:

- Verifica se a relação é **reflexiva**, **simétrica** e **transitiva**
- Calcula os **fechos reflexivo, simétrico e transitivo**
- Gera os grafos de saída em formato **DOT** (Graphviz)

## 💻 Como executar

**Linux**
```bash
gcc check-closure.c -o check-closure.bin -lm
./check-closure.bin <arquivo-entrada> <prefixo-saida>
```

**Windows**
```bash
gcc check-closure.c -o check-closure.exe
.\check-closure.exe <arquivo-entrada> <prefixo-saida>
```

Exemplo: `./check-closure.bin instancia_01.txt saida`

Para converter o grafo gerado em PDF (requer Graphviz):
```bash
dot -Tpdf saida.dot -o saida.pdf
```

## 📂 Arquivos

- `check-closure.c`: código-fonte
- `instancia_01.txt` a `instancia_04.txt`: entradas de teste

## 👥 Equipe

- [Kaua Teixeira Nascimento](https://github.com/Hey-Reymond)
- [Gabriel Mendonça de Oliveira](https://github.com/bielbieloliveirag8-eng)
- [Felipe de Castro Leal Ribeiro](https://github.com/FelipsCrl)
- [Sofia Maria Jesus Leal](https://github.com/sofialeall01)

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [`LICENSE`](LICENSE).
