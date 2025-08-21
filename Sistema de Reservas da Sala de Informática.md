# Sistema de Reservas da Sala de Informática

Um sistema web moderno e responsivo para gerenciar reservas de sala de informática, desenvolvido com HTML, CSS e JavaScript puro.

## 🚀 Funcionalidades

### ✨ Principais Recursos
- **Registro de Reservas**: Formulário intuitivo para cadastrar novas reservas
- **Visualização Dinâmica**: Tabela responsiva com todas as reservas registradas
- **Exclusão Individual**: Remover reservas específicas com confirmação
- **Limpeza Automática**: Excluir reservas com datas passadas
- **Relatório PDF**: Gerar e baixar relatório completo das reservas
- **Navegação Suave**: Scroll automático entre seções

### 🎨 Design e Interface
- **Design Moderno**: Interface limpa com cores suaves e elementos arredondados
- **Totalmente Responsivo**: Funciona perfeitamente em desktop e mobile
- **Feedback Visual**: Notificações toast e modais de confirmação
- **Acessibilidade**: Suporte a leitores de tela e navegação por teclado

## 📋 Como Usar

### 1. Registrar Nova Reserva
1. Preencha todos os campos obrigatórios:
   - Nome do Professor
   - Disciplina
   - Data da Reserva (não permite datas passadas)
   - Horário (Primeira a Quinta aula)
   - Turno (Matutino, Vespertino, Noturno)
2. Clique em "Registrar Reserva"
3. A reserva aparecerá automaticamente na tabela abaixo

### 2. Consultar Reservas
- Clique em "Consultar Reservas" para navegar até a lista
- As reservas são ordenadas por data e horário
- Visualize todas as informações em formato de tabela

### 3. Excluir Reservas
- **Individual**: Clique no botão "Excluir" ao lado de cada reserva
- **Antigas**: Use "Excluir Antigas" para remover reservas com datas passadas
- Todas as exclusões requerem confirmação

### 4. Gerar Relatório PDF
- Clique em "Imprimir Relatório (PDF)"
- O arquivo será baixado automaticamente
- Contém todas as reservas organizadas por data

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica e acessível
- **CSS3**: Design moderno com Flexbox/Grid e animações
- **JavaScript ES6+**: Funcionalidades interativas e armazenamento local
- **jsPDF**: Geração de relatórios em PDF
- **LocalStorage**: Persistência de dados no navegador

## 📁 Estrutura do Projeto

```
sistema-reservas/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos CSS
├── js/
│   └── app.js          # Funcionalidades JavaScript
├── README.md           # Documentação
├── PLANEJAMENTO.md     # Documentação técnica
└── TESTES_REALIZADOS.md # Relatório de testes
```

## 🔧 Instalação e Execução

1. **Download**: Baixe todos os arquivos do projeto
2. **Estrutura**: Mantenha a estrutura de pastas original
3. **Execução**: Abra o arquivo `index.html` em qualquer navegador moderno
4. **Pronto**: O sistema estará funcionando imediatamente

## 💾 Armazenamento de Dados

- Os dados são salvos automaticamente no **localStorage** do navegador
- As reservas persistem entre sessões
- Para limpar todos os dados, use as ferramentas de desenvolvedor do navegador

## 🌐 Compatibilidade

### Navegadores Suportados
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

### Dispositivos
- Desktop (1024px+)
- Tablet (768px - 1023px)
- Mobile (320px - 767px)

## 🎯 Recursos Técnicos

### Validações Implementadas
- Campos obrigatórios
- Data mínima (hoje)
- Verificação de conflitos de horário
- Sanitização de dados de entrada

### Funcionalidades Extras
- Modal de confirmação para exclusões
- Sistema de notificações toast
- Animações e transições suaves
- Estados de hover e focus
- Scroll suave entre seções

## 📞 Suporte

Para dúvidas ou problemas:
1. Verifique se todos os arquivos estão na estrutura correta
2. Certifique-se de que o JavaScript está habilitado no navegador
3. Teste em um navegador moderno e atualizado

## 📄 Licença

Este projeto foi desenvolvido para uso educacional e pode ser modificado conforme necessário.

---

**Desenvolvido com ❤️ para facilitar o gerenciamento de reservas da sala de informática.**

