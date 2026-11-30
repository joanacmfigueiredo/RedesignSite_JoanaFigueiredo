# Nome do aluno e identificação da turma

Joana Figueiredo - 26.0043

# Título e breve descrição do projeto

Redesign do Website do Metro do Porto

Este projeto consiste na criação de uma proposta de reformulação de um website institucional, tendo como tema o Metro do Porto.

O objetivo foi desenvolver um website de navegação simples e intuitiva, que permita aos utilizadores conhecer o Metro do Porto, consultar as diferentes linhas, acompanhar notícias e aceder aos contactos.

O projeto foi desenvolvido no âmbito da unidade curricular de HTML e CSS, aplicando os conhecimentos adquiridos ao longo das aulas.

# Ligação para o website publicado no GitHub Pages

GitHub Pages: https://joanacmfigueiredo.github.io/RedesignSite_JoanaFigueiredo/

Repositório GitHub: https://github.com/joanacmfigueiredo/RedesignSite_JoanaFigueiredo

# Descrição do conceito visual

A escolha do Metro do Porto surgiu da vontade de explorar um tema diferente do proposto inicialmente, o IEFP Rio Meão, aplicando os mesmos conhecimentos de HTML e CSS a um serviço de transporte público.

A identidade visual foi inspirada no universo do Metro do Porto, procurando transmitir modernidade, movimento e simplicidade.

A paleta de cores foi construída principalmente com diferentes tons de azul, associados à confiança e à mobilidade, complementados pelo amarelo como cor de destaque.

Foram também utilizadas cores específicas para identificar cada uma das seis linhas do Metro (A, B, C, D, E e F), facilitando a sua distinção visual.

A organização do website foi pensada para proporcionar uma navegação intuitiva, com um menu de acesso às principais secções: Sobre, Linhas, Notícias e Contactos.

# Tecnologias utilizadas, incluindo Bootstrap, caso se aplique

No desenvolvimento do projeto foram utilizadas as seguintes tecnologias:

1. HTML5: estruturação e organização dos conteúdos do website.
2. CSS3: criação da identidade visual, personalização dos elementos, variáveis CSS e transições.
3. Bootstrap 5.3.8: utilização do sistema de grelha, cartões, navegação, botões e componentes responsivos.
4. Bootstrap Icons: biblioteca de ícones.
5. Font Awesome: utilização de ícones, nomeadamente a seta do botão de navegação.
6. Git e GitHub: gestão e armazenamento do código-fonte e acompanhamento da evolução do projeto.
7. GitHub Pages: publicação do website.

O Bootstrap foi utilizado como apoio à construção do layout, sendo a apresentação visual personalizada através de CSS próprio.

# Descrição das diferenças entre os modos diurno e noturno

Foram implementados dois modos de visualização, permitindo ao utilizador alternar entre o modo diurno e o modo noturno através de uma checkbox presente no menu de navegação.

No modo diurno, predominam os fundos claros, nomeadamente o azul-claro e o branco, combinados com texto azul-escuro e elementos de destaque amarelos.

No modo noturno, os fundos passam a apresentar tons de azul mais escuros, enquanto os textos assumem cores claras, garantindo o contraste e a legibilidade.

A alteração dos temas foi realizada através de variáveis CSS, utilizando o seletor `:root:has(#modo-escuro:checked)`, evitando a duplicação dos estilos.

Foi também aplicada uma transição suave às cores de fundo e ao texto, tornando a mudança entre os dois modos mais agradável.

# Identificação das principais variáveis CSS

Foram utilizadas variáveis CSS para facilitar a organização e reutilização dos valores ao longo do projeto.

As principais variáveis são:

- `--cor-fundo`
- `--cor-superficie`
- `--cor-texto`
- `--cor-texto-secundario`
- `--cor-destaque`
- `--cor-suave`
- `--cor-linha`
- `--cor-cabecalho`
- `--raio`
- `--espaco`
- `--duracao`
- `--sombra`

Estas variáveis encontram-se organizadas no seletor `:root`, sendo alteradas no seletor correspondente ao modo noturno.

# Descrição de três transições, indicando as propriedades, as durações e as funções de temporização utilizadas

Foram implementadas várias transições CSS para tornar a interação com o website mais dinâmica.

## 1. Mudança entre o modo diurno e noturno

- Propriedades: `background-color` e `color`.
- Duração: 250ms.
- Temporização: `ease` (predefinida).
- Aplicação: alteração suave das cores da página quando o utilizador muda de tema.

## 2. Transição dos botões

- Propriedade: `background-color`.
- Duração: 400ms.
- Temporização: `ease` (predefinida).
- Aplicação: alteração da cor dos botões quando o utilizador passa o rato sobre eles.

## 3. Transição do contorno dos cartões

- Propriedade: `border-color`.
- Duração: 0,5 segundos.
- Temporização: `linear`.
- Aplicação: alteração da cor do contorno dos cartões quando o utilizador passa o rato sobre eles.

Adicionalmente, foi criada uma animação no botão «Planear Viagem», com alterações na posição do texto, na largura da área da seta e no tamanho do ícone, utilizando diferentes durações e funções de temporização (`ease-out`, `ease-in` e `linear`).

Foi também aplicada uma transição de brilho à imagem do mapa, através da propriedade `filter`.

# Fontes das imagens, dos ícones e de outros recursos externos

Foram utilizados os seguintes recursos:

- Logótipo do Metro do Porto: https://www.metrodoporto.pt/metrodoporto/layout/metroportologo.svg
- Imagem principal: https://andante.pt/wp-content/uploads/2023/03/Cartao-Andante-Azul.webp
- Imagem do mapa: https://agendaculturalporto.org/wp-content/uploads/2024/03/mapa-metro-do-Porto.jpg
- Imagem das linhas: https://www.vounajanela.com/wp-content/uploads/2015/05/Metro_do_Porto.svg_.png
- Favicon: Criei especificamente para o projeto.
- Bootstrap: https://getbootstrap.com/
- Bootstrap Icons: https://icons.getbootstrap.com/
- Font Awesome: https://fontawesome.com/

Os recursos gráficos locais encontram-se organizados na pasta images.

# Dificuldades encontradas e soluções adotadas

Durante o desenvolvimento do projeto surgiram algumas dificuldades.

Uma das principais dificuldades foi a implementação dos modos diurno e noturno, de forma a garantir que as diferentes secções do website apresentavam cores coerentes e mantinham uma boa legibilidade. Esta questão foi resolvida através da utilização de variáveis CSS, permitindo alterar as cores de forma centralizada.

Outra dificuldade foi a adaptação do website a diferentes tamanhos de ecrã. Para resolver este problema, foi utilizado o sistema de grelha do Bootstrap, nomeadamente as classes responsivas, permitindo reorganizar os cartões e os conteúdos conforme a dimensão do dispositivo.

A criação de transições e animações também exigiu alguma experimentação, especialmente no botão «Planear Viagem», onde foram combinadas diferentes propriedades e funções de temporização.

Por fim, foi necessário organizar a navegação entre diferentes páginas HTML, garantindo que as ligações e os caminhos relativos funcionavam corretamente.

Estas dificuldades permitiram consolidar os conhecimentos de HTML e CSS e compreender melhor a importância da organização do código e da experiência de utilização.