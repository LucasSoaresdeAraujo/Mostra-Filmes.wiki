# Importações
```
import 'dart:convert'; // Usado para converter o JSON (texto) em objetos Dart.
import 'package:flutter/material.dart'; // Biblioteca principal do Flutter para criar a interface.
import 'package:url_launcher/url_launcher.dart'; // Permite abrir links externos no navegador ou apps.
```
# Função Principal
```
void main() {
  runApp(const FiveFilmesApp());
}
```

main(): Ponto de entrada do app.

runApp(): Inicializa o app e renderiza o widget raiz.

FiveFilmesApp(): Widget principal do aplicativo.

# Classe FiveFilmesApp
```
class FiveFilmesApp extends StatelessWidget {
  ...
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: "5ive Filmes",
      debugShowCheckedModeBanner: false,
      theme: ThemeData(...),
      home: const FilmesPage(),
    );
  }
}
```

StatelessWidget: Componente sem estado (não muda dinamicamente).

MaterialApp: Estrutura base para apps Flutter com design Material.

title: Título do app.

theme: Define tema escuro e cor primária vermelha.

home: Página inicial, que é a FilmesPage.

# Classe Modelo: Filme
```
class Filme {
  ...
  Filme({...});
  factory Filme.fromJson(Map<String, dynamic> json) {...}
}
```

Define um modelo de dados para os filmes.

Contém propriedades como: nome, diretor, elenco, imagens, etc.

factory Filme.fromJson(...): Construtor que cria objetos Filme a partir de um JSON (mapa de dados).

 # Página de Lista de Filmes (FilmesPage)
```
class FilmesPage extends StatelessWidget {
  ...
  final data = jsonDecode(jsonFilmes);
  final filmes = (data['app']['catalogo'] as List).map(...).toList();
  ...
}
```

Lê o JSON de filmes da variável jsonFilmes.

Converte cada item da lista em um objeto Filme.

Exibe a lista usando ListView.builder.

Detalhes do ListView.builder:

itemCount: número de filmes.

itemBuilder: monta cada item (card do filme).

Usa ListTile para exibir título, gênero e imagem.

onTap: quando clicado, abre a tela de detalhes (FilmeDetalhesPage).

# Página de Detalhes (FilmeDetalhesPage)
```
class FilmeDetalhesPage extends StatelessWidget {
  final Filme filme;
  ...
}
```

Recebe o filme selecionado da tela anterior.

Mostra todas as informações do filme, como:

Data, diretor, elenco, sinopse

Imagens em rolagem horizontal

Botões para links oficiais (site, redes sociais)

Função de abrir link:
```
void _abrirLink(String url) async {
  final uri = Uri.parse(url);
  if (await canLaunchUrl(uri)) {
    await launchUrl(uri, mode: LaunchMode.externalApplication);
  }
}
```

Verifica se é possível abrir o link e faz isso no navegador/app externo.

# JSON de Filmes (jsonFilmes)
```
const jsonFilmes = '''{ ... }''';
```

Contém os dados dos filmes em formato JSON.

Cada item tem:

id, nome, data_lancamento, diretor, etc.

imagens: lista de nomes de imagens.

redes: mapa com URLs do Facebook, Instagram, Twitter.

# Extras (detalhes visuais e funcionais)
```
Image.asset(...): carrega imagem de arquivos locais (pasta assets/).
```

```
SizedBox: define espaçamento ou tamanho fixo.
```

```
ClipRRect: arredonda as bordas das imagens.
```

```
SingleChildScrollView: permite rolar o conteúdo verticalmente.
```

```
ListView.separated: exibe imagens com espaço entre elas.
```

```
ElevatedButton: botão com elevação, usado para abrir os links oficiais.
```