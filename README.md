# Sistema Acadêmico: Herança (Acoplamento Forte) vs. Composição (Baixo Acoplamento)

Este repositório apresenta a implementação prática de um modelo simplificado de gerenciamento acadêmico desenvolvido em Python Orientado a Objetos para demonstrar a diferença estrutural entre **Herança** e **Composição**.

## Objetivo do Projeto

- **Abordagem com Herança (`PessoaHeranca`, `AlunoHeranca`, `ProfessorHeranca`):** Demonstra o acoplamento forte gerado por hierarquias rígidas. Caso um professor se matricule em um curso ou um aluno atue como monitor/docente, o modelo exige duplicação de cadastro ou criação de subclasses híbridas.
- **Abordagem com Composição (`PessoaComposicao`, `PerfilAluno`, `PerfilProfessor`):** Demonstra o baixo acoplamento e a flexibilidade em tempo de execução, permitindo que uma mesma instância de `PessoaComposicao` receba e acumule múltiplos vínculos acadêmicos sem alterar a estrutura de classes.

## Como Executar

1. Certifique-se de ter o **Python 3.10+** instalado (ou utilize o Google Colab).
2. Baixe o arquivo `sistema_academico_composicao.py`.
3. Execute no terminal:

```bash
python sistema_academico_composicao.py
