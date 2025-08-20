# Projeto LESS - Exercício M17

Este projeto demonstra a conversão de um site HTML/CSS para LESS, utilizando diversos recursos do pré-processador.

## Estrutura do Projeto

```
├── less/                          # Arquivos LESS organizados em módulos
│   ├── styles.less               # Arquivo principal que importa todos os módulos
│   ├── variables.less            # Variáveis do projeto
│   ├── mixins.less               # Mixins e funções reutilizáveis
│   ├── maps.less                 # Mapas de configurações
│   ├── base.less                 # Reset e estilos base
│   ├── header.less               # Estilos do cabeçalho
│   ├── products.less             # Estilos da seção de produtos
│   └── responsive.less           # Media queries responsivas
├── css/                          # CSS compilado
│   └── styles.css               # Arquivo CSS final
├── images/                       # Imagens do projeto
└── FrontEnd m17_supportmaterial_execise_index.html  # Página HTML
```

## Recursos LESS Utilizados

### 1. **Variáveis**
- Cores principais e secundárias
- Espaçamentos padronizados
- Breakpoints para responsividade
- Configurações de tipografia

### 2. **Divisão de Arquivos**
- Organização modular por funcionalidade
- Arquivo principal que importa todos os módulos
- Separação clara entre variáveis, mixins e estilos

### 3. **Mixins**
- `.reset()` - Reset CSS básico
- `.container()` - Container responsivo
- `.flex-center()` - Alinhamento flexbox
- `.button()` - Botões padronizados
- `.grid()` - Grid responsivo
- `.responsive-image()` - Imagens responsivas

### 4. **Mapas**
- Mapa de breakpoints
- Mapa de espaçamentos
- Mapa de cores
- Mapa de configurações de grid

### 5. **Escapings**
- Utilizado nas media queries para interpolação de variáveis

## Como Compilar

1. Instale as dependências:
```bash
npm install
```

2. Compile o LESS:
```bash
npx lessc less/styles.less css/styles.css
```

## Melhorias Implementadas

- **Organização modular**: Cada funcionalidade em seu próprio arquivo
- **Reutilização**: Mixins para evitar repetição de código
- **Manutenibilidade**: Variáveis centralizadas para fácil modificação
- **Escalabilidade**: Estrutura preparada para expansão do projeto
