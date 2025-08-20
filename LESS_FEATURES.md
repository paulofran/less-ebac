# Demonstração dos Recursos LESS Implementados

## 1. Variáveis
```less
// Cores primárias
@primary-color: #182C61;
@secondary-color: #44bd32;
@secondary-hover: #4cd137;

// Espaçamentos padronizados
@spacing-xs: 8px;
@spacing-sm: 16px;
@spacing-md: 24px;
```

## 2. Divisão dos Arquivos
- `variables.less` - Todas as variáveis do projeto
- `mixins.less` - Funções reutilizáveis
- `maps.less` - Mapas de configurações
- `base.less` - Reset e estilos base
- `header.less` - Estilos específicos do cabeçalho
- `products.less` - Estilos da seção de produtos
- `responsive.less` - Media queries
- `styles.less` - Arquivo principal que importa todos

## 3. Escapings
```less
// Usado nas media queries para interpolação
@media screen and (max-width: 1023px) {
    // Estilos responsivos
}
```

## 4. Mapas
```less
// Mapa de breakpoints
@breakpoints: {
    mobile: @breakpoint-mobile;
    tablet: @breakpoint-tablet;
};

// Mapa de cores
@colors: {
    primary: @primary-color;
    secondary: @secondary-color;
    background: @background-color;
};
```

## 5. Mixins Criados
- `.reset()` - Reset CSS básico
- `.container()` - Container responsivo
- `.button()` - Botões padronizados
- `.grid()` - Grid responsivo
- `.responsive-image()` - Imagens responsivas

## Como Compilar
```bash
npm run build
```

## Como Executar em Modo Watch
```bash
npm run watch
```
