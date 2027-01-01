# RookReview

Analisa suas partidas de xadrez no computador e ajuda a treinar: mostra os erros, explica o motivo, faz você refazer as posições e treina suas aberturas. Grátis, para **Windows** e **Linux**, sem precisar instalar mais nada.

> **Versão beta.** O programa ainda está em testes e pode ter falhas.
>
> O RookReview não é feito, apoiado nem autorizado pelo Chess.com ou pelo Lichess.

## Baixar e abrir

Abra a página de [**downloads**](https://github.com/RookHub/RookReview-Downloads/releases), escolha a versão mais nova e, em **Assets**, baixe o arquivo do seu sistema. Os que se chamam "Source code" são só este tutorial.

### Windows 10 ou 11 (64 bits)

1. Baixe o arquivo que termina em `Windows.exe` e abra.
2. Se aparecer "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o programa ainda não tem assinatura digital, que é paga. Só faça isso com o arquivo baixado desta página.
3. Aceite os termos e clique em **Avançar** até o fim. Não precisa de senha de administrador.
4. Abra o **RookReview** pelo menu Iniciar.

Para remover: Configurações, Aplicativos, RookReview, Desinstalar.

### Linux (64 bits)

1. Baixe o arquivo que termina em `Linux.AppImage`.
2. Clique nele com o botão direito, abra **Propriedades** e permita **executar como programa**. No terminal: `chmod +x RookReview-*.AppImage`.
3. Abra com dois cliques.

Para remover, apague o arquivo.

## Tutorial

As telas abaixo usam um jogador e partidas inventados.

### 1. Buscar suas partidas

Escreva seu usuário do Chess.com ou do Lichess e clique em **Buscar**. Não precisa de senha. Da próxima vez, o programa busca sozinho ao abrir.

![Tela inicial com o campo do usuário](imagens/1-usuario.png)

### 2. Analisar

- **Uma partida:** clique nela na lista. **V**, **D** e **E** são vitória, derrota e empate, e a precisão à direita é a sua.
- **Várias:** clique em **Analisar 3 partidas**, embaixo da lista. O número é o de partidas da lista que ainda faltam. Pode levar de alguns segundos a mais de um minuto por partida, conforme o computador. Dá para parar e continuar depois.

As duas escolhas acima das partidas dizem quantas buscar (30, 50, 100 ou 200 de cada site) e de qual ritmo. Para trocar o usuário, clique em **Contas**.

![Lista de partidas com o botão de analisar](imagens/2-partidas.png)

### 3. Ver os erros de uma partida

Use ← → ou os botões para passar os lances e **Próximo erro** para pular direto para eles. O texto diz qual era o melhor lance e explica o motivo do erro, quando ele é claro. A seta azul mostra o melhor lance a partir da posição na tela: depois de um erro, é a resposta do adversário.

Para testar outra ideia, mexa as peças no tabuleiro; `Esc` volta à partida.

![Partida aberta em um erro grave, com o motivo](imagens/3-analise.png)

### 4. Descobrir o que mais atrapalha

**Resumo do meu jogo** começa pelos problemas que mais aparecem nas partidas que você não venceu. Precisa de 10 partidas analisadas. **Ver partidas** abre cada uma no lance certo, e **Treinar** treina só aquele tipo de erro.

No alto, escolha quantas partidas contar: todas ou só as últimas 20, 50, 100 ou 200. Com um corte, a precisão e o aproveitamento aparecem ao lado dos de todas as partidas, para você ver se melhorou.

![Resumo com os três problemas mais comuns](imagens/4-resumo.png)

### 5. Treinar seus erros

**Treinar meus erros** mostra a posição antes do seu erro e pede um lance melhor. Quem erra vê a posição de novo em 2 dias; quem acerta, em 3, 7 e 21 dias, e depois ela sai do treino.

![Treino depois de uma resposta certa](imagens/5-treino.png)

### 6. Treinar suas aberturas

**Minhas aberturas** mostra o que você joga, quanto pontua e onde mais perde. **Treinar daqui** joga a abertura contra você, com lances bons, ruins e armadilhas.

![Aberturas do jogador, com o botão de treinar](imagens/6-aberturas.png)

As análises ficam só no seu computador. O programa usa a internet apenas para buscar as partidas.

## Mais detalhes

**Partidas**
- **Do tabuleiro de verdade:** abra o arquivo que o RookSync, nosso app de celular ainda em desenvolvimento, criou. Em **Contas**, escreva em **Meus nomes, no tabuleiro** o nome que você usa nessas partidas. Elas entram no resumo e no treino, e dá para ver só as do tabuleiro ou só as da internet.
- **De outro lugar:** cole o PGN, abra ou arraste um arquivo.
- **Setas:** arrastar com o botão direito desenha uma seta; clicar com ele marca a casa. Repetir apaga uma, e clicar com o esquerdo apaga todas. Trocar de lance também limpa.

**Resumo**
- **O que entra:** todas as partidas já analisadas dos usuários e nomes informados em **Contas**, não só as da lista. A escolha no alto separa rápida, blitz e os outros ritmos.
- **Problemas que ele procura:** vantagens que escapam, respostas que você não viu, erros com pressa, derrotas por tempo e desistências em posição boa. Ele conta o que aconteceu, sem afirmar que foi a causa da derrota.
- **Aproveitamento:** vitória vale 1 ponto, empate vale meio e derrota vale 0.
- **Também mostra:** precisão ao longo do tempo, erros por fase e por tempo no relógio, e resultado por cor e abertura.

**Treino dos erros**
- **O que vale como acerto:** qualquer lance que o motor não considere erro. Só a primeira tentativa conta.
- **Depois da resposta:** ← → ou um clique no lance passam a melhor linha no tabuleiro. A **linha do erro** mostra o que o adversário responderia.
- **Escolher o que treinar:** as listas no alto filtram por gravidade, fase, cor, abertura, ritmo, problema, lugar da partida ou só as partidas mais novas.

**Aberturas**
- **O que entra:** as partidas analisadas e as da lista "Últimas de". Dá para andar com ← →, na tabela ou jogando no tabuleiro.
- **Adversário do treino:** depois que erra uma vez, ele resiste. Os lances vêm das suas partidas, das aberturas com nome e do motor, que sabe o que é ruim, mas não com que frequência as pessoas jogam.
- **O que você errar** volta em 2, 3, 7 e 21 dias, sempre no começo do treino.

**Chess960**
- O programa abre essas partidas, mas só analisa se o Stockfish estiver instalado no computador e puder ser aberto pelo comando `stockfish`.

**Precisão**
- A conta é própria da RookHub. O número não é o mesmo do Chess.com nem do Lichess.

**Seus dados**
- Ficam só neste computador: em `%LOCALAPPDATA%\RookReview` no Windows e em `~/.local/share/rookreview` no Linux. Desinstalar o programa não apaga essa pasta.

| Tecla | Ação |
|---|---|
| ← → | Lance anterior e próximo |
| ↑ ↓ ou Home, End | Início e fim |
| E | Próximo erro |
| F | Girar o tabuleiro |
| M | Ligar e desligar o som |

## Apoiar

O RookReview é grátis e continua grátis. Se ele ajudou você e quiser apoiar o projeto, pode mandar qualquer valor por Pix. É opcional e não libera nada a mais.

<img src="imagens/apoiar.png" alt="QR code do Pix" width="220">

Pix copia e cola:

```
00020101021126580014br.gov.bcb.pix01363425dfab-5af4-4463-84a7-292e49c124195204000053039865802BR5919HANRRI K R DA SILVA6008TERESINA62070503***63046773
```

Antes de confirmar, veja se o nome de quem recebe é **HANRRI K R DA SILVA**.

## Achou um problema?

Conte em [Issues](https://github.com/RookHub/RookReview-Downloads/issues): o que você fez, o que apareceu e se usa Windows ou Linux. Se puder, mande uma captura de tela. A página é pública, então não ponha dados pessoais.

## Termos de uso

Gratuito, de código fechado, feito por Hanrri Kleber e Antonio Gemesson. Pode usar à vontade; para indicar, passe o endereço desta página. Os termos completos estão em [LICENSE](LICENSE), e os componentes de terceiros, em [terceiros.md](terceiros.md).
