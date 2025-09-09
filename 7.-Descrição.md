# Inicialização do aplicativo

A execução do aplicativo se inicia com a função main(), que é o ponto de entrada obrigatório em qualquer aplicação Dart. É nela que o Flutter é iniciado por meio da função runApp(), a qual recebe como argumento o widget principal da aplicação, chamado FiveFilmesApp. Esse widget é responsável por construir toda a interface inicial do app. Sem essa chamada, o Flutter não saberia por onde começar a construir os widgets.
```
void main() {
  runApp(const FiveFilmesApp());
}
```
# Widget principal: FiveFilmesApp

O widget FiveFilmesApp é a raiz da aplicação. Ele estende StatelessWidget, ou seja, é um componente visual que não muda seu estado interno. Dentro do seu método build, ele retorna um MaterialApp, que é o container de todo o app. É nesse ponto que definimos o título da aplicação, o tema visual (neste caso, um tema escuro com cores vermelhas), e a tela inicial (FilmesPage).
```
class FiveFilmesApp extends StatelessWidget {
  const FiveFilmesApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: "5ive Filmes",
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        brightness: Brightness.dark,
        primarySwatch: Colors.red,
      ),
      home: const FilmesPage(),
    );
  }
}
```
# Modelagem de dados: Classe Filme

A classe Filme define a estrutura de um filme dentro da aplicação. Essa classe funciona como um modelo de dados (data model) e possui os atributos que representam todas as informações relevantes sobre um filme: título, data de lançamento, diretor, elenco, imagens, entre outros. Além disso, ela possui um método fromJson que permite transformar um mapa JSON (recebido da decodificação da string JSON) em uma instância dessa classe.
```
class Filme {
  final int id;
  final String nome;
  final String dataLancamento;
  final String diretor;
  final String genero;
  final String duracao;
  final List<String> elenco;
  final String sinopse;
  final List<String> imagens;
  final String link;
  final Map<String, String> redes;

  Filme({
    required this.id,
    required this.nome,
    required this.dataLancamento,
    required this.diretor,
    required this.genero,
    required this.duracao,
    required this.elenco,
    required this.sinopse,
    required this.imagens,
    required this.link,
    required this.redes,
  });

  factory Filme.fromJson(Map<String, dynamic> json) {
    return Filme(
      id: json['id'],
      nome: json['nome'],
      dataLancamento: json['data_lancamento'],
      diretor: json['diretor'],
      genero: json['genero'],
      duracao: json['duracao'],
      elenco: List<String>.from(json['elenco']),
      sinopse: json['sinopse'],
      imagens: List<String>.from(json['imagens']),
      link: json['link'],
      redes: Map<String, String>.from(json['redes']),
    );
  }
}
```
# Página inicial: FilmesPage

A FilmesPage é a primeira tela visualizada ao iniciar o aplicativo. Nela é feito o carregamento e a conversão dos dados do JSON embutido em objetos da classe Filme. Isso ocorre através da função jsonDecode, que transforma a string JSON em uma estrutura de mapa, e então essa estrutura é mapeada para a lista de objetos Filme.
```
final data = jsonDecode(jsonFilmes);
final filmes = (data['app']['catalogo'] as List)
    .map((f) => Filme.fromJson(f))
    .toList();
```

Depois disso, a interface é construída utilizando um ListView.builder, que é um componente ideal para listas dinâmicas e performáticas. Para cada filme, é criado um Card que mostra a miniatura da imagem, o nome do filme com fonte aumentada, e o gênero como subtítulo. Ao clicar em um item da lista, o usuário é redirecionado para a página de detalhes daquele filme por meio de Navigator.push.
```
class FilmesPage extends StatelessWidget {
  const FilmesPage({super.key});

  @override
  Widget build(BuildContext context) {
    final data = jsonDecode(jsonFilmes);
    final filmes = (data['app']['catalogo'] as List)
        .map((f) => Filme.fromJson(f))
        .toList();

    return Scaffold(
      appBar: AppBar(title: const Text("5ive Filmes")),
      body: ListView.builder(
        itemCount: filmes.length,
        itemBuilder: (context, index) {
          final filme = filmes[index];
          return SizedBox(
            height: 150,
            child: Card(
              child: ListTile(
                contentPadding: const EdgeInsets.all(16),
                leading: Image.asset(
                  "assets/${filme.imagens.first}",
                  width: 100,
                  fit: BoxFit.cover,
                ),
                title: Text(
                  filme.nome,
                  style: const TextStyle(fontSize: 35),
                ),
                subtitle: Text(filme.genero),
                onTap: () {
                  Navigator.push(
                    context,
                    MaterialPageRoute(
                      builder: (_) => FilmeDetalhesPage(filme: filme),
                    ),
                  );
                },
              ),
            ),
          );
        },
      ),
    );
  }
}
```
# Página de detalhes: FilmeDetalhesPage

A FilmeDetalhesPage é exibida quando o usuário toca em um filme da lista. Essa tela apresenta todas as informações detalhadas sobre o filme selecionado. Isso inclui a data de lançamento, o diretor, o gênero, a duração e o elenco. O elenco é exibido como uma lista de itens de texto.

Também é exibida a sinopse do filme, e uma galeria horizontal com imagens relacionadas. As imagens são renderizadas em um ListView.separated na direção horizontal, com espaçamento entre os itens.
```
SingleChildScrollView(
  padding: const EdgeInsets.all(12),
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.start,
    children: [
      Text("Data de Lançamento: ${filme.dataLancamento}"),
      Text("Diretor: ${filme.diretor}"),
      Text("Gênero: ${filme.genero}"),
      Text("Duração: ${filme.duracao}"),
      ...
      SizedBox(
        height: 180,
        child: ListView.separated(
          scrollDirection: Axis.horizontal,
          itemCount: filme.imagens.length,
          itemBuilder: (context, index) {
            return ClipRRect(
              borderRadius: BorderRadius.circular(12),
              child: Image.asset(
                "assets/${filme.imagens[index]}",
                width: 200,
                fit: BoxFit.cover,
              ),
            );
          },
          separatorBuilder: (_, __) => const SizedBox(width: 10),
        ),
      ),
```

Além disso, há botões que permitem abrir o site oficial do filme e suas redes sociais. Para isso, é usada a função _abrirLink, que utiliza o pacote url_launcher para abrir URLs externas em um navegador ou aplicativo apropriado.
```
void _abrirLink(String url) async {
  final uri = Uri.parse(url);
  if (await canLaunchUrl(uri)) {
    await launchUrl(uri, mode: LaunchMode.externalApplication);
  }
}
```

Os botões são configurados da seguinte forma:
```
ElevatedButton(
  onPressed: () => _abrirLink(filme.link),
  child: const Text(" Site Oficial"),
),
ElevatedButton(
  onPressed: () => _abrirLink(filme.redes['facebook']!),
  child: const Text(" Facebook"),
),
...
```
Fonte de dados: JSON local embutido

A variável jsonFilmes armazena os dados dos filmes como uma string constante no formato JSON. Esse JSON contém uma lista de filmes dentro da chave "catalogo", cada um com todos os dados que a interface requer. As imagens referenciadas devem estar presentes na pasta assets/, e essa pasta deve ser declarada corretamente no pubspec.yaml.
```
const jsonFilmes = '''
{
  "app": {
    "catalogo": [
      {
        "id": 1,
        "nome": "Um Lugar Silencioso",
        ...
        "imagens": ["quiet.jpg","quiet1.jpg","quiet2.jpg","quiet3.jpg"],
        "link": "https://www.imdb.com/title/tt6644200/",
        "redes": {
          "facebook": "...",
          "instagram": "...",
          "twitter": "..."
        }
      },
      ...
    ]
  }
}
''';
```