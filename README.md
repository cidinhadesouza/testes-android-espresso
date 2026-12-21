# Testes de UI Android com Espresso — Projeto DIO

Projeto desenvolvido por **Cidinha de Souza** na formação de Quality Assurance da DIO,
na disciplina de testes em aplicativos Android com Espresso.

## Sobre o projeto

O aplicativo base é o **TO-DO Notes**, app de lista de tarefas do codelab oficial
de testes Android do Google (Advanced Android Kotlin Testing). Nele é possível
criar tarefas, marcar como concluídas, filtrar e excluir.

O foco do projeto é a **automação de testes de interface (UI)** com a biblioteca
**Espresso**, validando os fluxos principais do app do ponto de vista do usuário:
encontrar o elemento na tela (`onView`), executar a ação (`perform`) e conferir
o resultado (`check`).

## Cenários de teste automatizados

### TasksFragmentTest — tela de lista de tarefas
- `clickAddTaskButton_navigateToAddEditFragment`: ao tocar no botão de adicionar
  tarefa, o app navega para a tela de criação/edição de tarefa.
- `clickTask_navigateToDetailFragmentOne`: ao tocar em uma tarefa da lista,
  o app navega para a tela de detalhes daquela tarefa.

### TaskDetailFragmentTest — tela de detalhes da tarefa
- Valida a exibição dos dados da tarefa selecionada na tela de detalhes.

## Conceitos trabalhados

- Estrutura de um teste com Espresso: `onView` + `perform` + `check`
- Sincronização automática do Espresso (sem esperas manuais)
- Testes instrumentados (`androidTest`) rodando no emulador/dispositivo
- Repositório falso (test double) para isolar o teste dos dados reais
- Organização dos testes por tela (fragment)

## Como executar

1. Abra o projeto no Android Studio.
2. Aguarde a sincronização do Gradle.
3. Rode os testes instrumentados em `app/src/androidTest` com um emulador
   ou dispositivo conectado (botão de play ao lado da classe de teste).

## Referências

- Documentação oficial do Espresso:
  https://developer.android.com/training/testing/espresso?hl=pt-br
- Palestra "Testing Robots" (padrão Robot), de Jake Wharton:
  https://jakewharton.com/testing-robots/
- Codelab de testes Android do Google (código base do app TO-DO Notes)

---

*Projeto de estudo entregue na DIO por Cidinha de Souza.*
