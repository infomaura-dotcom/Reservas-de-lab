# Sistema de Reservas da Sala de Informática - Planejamento

## Arquitetura do Projeto

### Estrutura de Arquivos
```
sistema-reservas/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos principais
├── js/
│   └── app.js          # Funcionalidades JavaScript
└── assets/             # Recursos (ícones, imagens)
```

## Design e Layout

### Paleta de Cores
- **Primária**: #3B82F6 (Azul moderno)
- **Secundária**: #1E40AF (Azul escuro)
- **Fundo**: #F8FAFC (Cinza muito claro)
- **Cards**: #FFFFFF (Branco)
- **Texto**: #1F2937 (Cinza escuro)
- **Texto secundário**: #6B7280 (Cinza médio)
- **Sucesso**: #10B981 (Verde)
- **Perigo**: #EF4444 (Vermelho)

### Tipografia
- **Fonte principal**: 'Inter', sans-serif
- **Títulos**: 24px-32px, peso 600-700
- **Subtítulos**: 18px-20px, peso 500-600
- **Corpo**: 14px-16px, peso 400

### Componentes Principais

1. **Header**
   - Título centralizado
   - Gradiente sutil de fundo

2. **Card de Formulário**
   - Sombra suave
   - Bordas arredondadas (12px)
   - Padding generoso
   - Campos organizados em grid responsivo

3. **Card de Reservas**
   - Tabela responsiva
   - Botões de ação por linha
   - Paginação se necessário

4. **Botões**
   - Bordas arredondadas (8px)
   - Estados hover e active
   - Ícones quando apropriado

## Funcionalidades Técnicas

### Armazenamento
- LocalStorage para persistência de dados
- Estrutura JSON para reservas

### Responsividade
- Mobile-first approach
- Breakpoints: 640px, 768px, 1024px
- Grid flexível para formulários
- Tabela responsiva com scroll horizontal

### Validações
- Campos obrigatórios
- Validação de datas (não permitir datas passadas)
- Verificação de conflitos de horário

### Funcionalidades Especiais
- Geração de PDF usando jsPDF
- Scroll suave para navegação
- Animações CSS para feedback visual
- Confirmações para exclusões

## Estrutura de Dados

```javascript
{
  id: timestamp,
  professor: "Nome do Professor",
  disciplina: "Nome da Disciplina",
  data: "YYYY-MM-DD",
  horario: "Primeira aula",
  turno: "Matutino",
  timestamp: Date.now()
}
```

