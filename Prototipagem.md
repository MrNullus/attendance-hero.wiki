# Protótipo

<!-- TOC -->
* [Protótipo](#protótipo)
  * [Cores:](#cores)
  * [Fonts](#fonts)
  * [Elementos Visuais](#elementos-visuais)
<!-- TOC -->

## Cores:
```scss
$color-white: rgba(255, 255, 255, 1);
$color-green: rgba(68, 214, 44, 1);
$color-turquoise: rgba(0, 255, 204, 1);
$color-blue: rgba(0, 149, 255, 1);
$color-pink: rgba(239, 91, 123, 1);
$color-black: rgba(0, 0, 0, 1);
$color-yellow: rgba(224, 159, 18, 1);
$color-purple: rgba(152, 72, 237, 1);
```

## Fonts
```scss
// Caminhos das fontes locais
$font-path: '../fonts/';

// Definindo as fontes locais
@font-face {
  font-family: 'Lexend';
  src: url('#{$font-path}Lexend-Regular.woff2') format('woff2'),
       url('#{$font-path}Lexend-Regular.woff') format('woff');
  font-weight: 400;
  font-style: normal;
}

@font-face {
  font-family: 'Comfortaa';
  src: url('#{$font-path}Comfortaa-Regular.woff2') format('woff2'),
       url('#{$font-path}Comfortaa-Regular.woff') format('woff');
  font-weight: 400;
  font-style: normal;
}

// Definindo as variáveis para as fontes
$font-title: 'Lexend', sans-serif;
$font-body: 'Comfortaa', cursive;
```

## Elementos Visuais
Estão em `public`