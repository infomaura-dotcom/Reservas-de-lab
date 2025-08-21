# Sistema de Reservas V2 - Planejamento das Novas Funcionalidades

## Novas Funcionalidades Solicitadas

### 1. Seleção de Múltiplas Aulas
- **Implementação**: Checkboxes para cada aula (Primeira, Segunda, Terceira, Quarta, Quinta)
- **Interface**: Grid de checkboxes organizados horizontalmente
- **Validação**: Pelo menos uma aula deve ser selecionada

### 2. Campo de Série
- **Opções**: 
  - Ensino Fundamental: 6º ano, 7º ano, 8º ano, 9º ano
  - Ensino Médio: 1º ano, 2º ano, 3º ano
- **Interface**: Select dropdown agrupado por nível de ensino

### 3. Campo "O que será feito"
- **Tipo**: Textarea para descrição da atividade
- **Validação**: Campo obrigatório
- **Placeholder**: "Descreva a atividade que será realizada..."

### 4. Seleção de Recursos
- **Opções**: 
  - Sala de Informática
  - Tablets
  - Celulares
- **Interface**: Radio buttons (seleção única)
- **Validação**: Um recurso deve ser selecionado

## Modificações na Estrutura de Dados

```javascript
{
  id: timestamp,
  professor: "Nome do Professor",
  disciplina: "Nome da Disciplina", 
  serie: "6º ano", // Nova propriedade
  data: "YYYY-MM-DD",
  aulas: ["Primeira aula", "Segunda aula"], // Array de aulas selecionadas
  turno: "Matutino",
  atividade: "Descrição da atividade", // Nova propriedade
  recurso: "Sala de Informática", // Nova propriedade
  timestamp: Date.now()
}
```

## Modificações na Interface

### Layout do Formulário
1. **Linha 1**: Professor, Disciplina, Série
2. **Linha 2**: Data, Turno
3. **Linha 3**: Aulas (checkboxes em grid)
4. **Linha 4**: Recursos (radio buttons)
5. **Linha 5**: Atividade (textarea full-width)
6. **Linha 6**: Botões de ação

### Tabela de Reservas
- **Nova coluna**: Série
- **Nova coluna**: Aulas (exibir como lista)
- **Nova coluna**: Atividade (truncada com tooltip)
- **Nova coluna**: Recurso
- **Ajuste**: Responsividade para mais colunas

## Validações Adicionais

### Conflitos de Reserva
- Verificar se há conflito para cada aula selecionada
- Considerar o recurso na verificação de conflito
- Exemplo: Não permitir duas reservas de "Tablets" na mesma aula/turno/data

### Interface de Conflitos
- Mostrar quais aulas específicas têm conflito
- Permitir ajuste da seleção de aulas

## Melhorias de UX

### Seleção de Aulas
- Botões "Selecionar Todas" e "Limpar Seleção"
- Indicação visual das aulas selecionadas

### Campo de Atividade
- Contador de caracteres
- Limite máximo (ex: 500 caracteres)

### Recursos
- Ícones visuais para cada tipo de recurso
- Descrição adicional quando necessário

## Considerações Técnicas

### Performance
- Otimizar validação de conflitos para múltiplas aulas
- Implementar debounce para validações em tempo real

### Acessibilidade
- Labels apropriados para checkboxes e radio buttons
- Navegação por teclado
- Leitores de tela

### Responsividade
- Adaptar layout para dispositivos móveis
- Considerar scroll horizontal para tabela expandida
- Colapsar colunas menos importantes em telas pequenas

