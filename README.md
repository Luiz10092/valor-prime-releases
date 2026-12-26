# Valor Prime

Painel para acompanhar até quatro contas de **Valor Idle** numa janela só: exp/h e ouro/h medidos de verdade, quanto tempo falta para cada herói chegar ao nível que você quer, simulador de food e comparação de mapas.

É um projeto de jogador, sem ligação com a equipe do Valor Idle.

## Como instalar

1. Baixe o [**Valor.Prime.exe**](../../releases/latest/download/Valor.Prime.exe) (Windows 64 bits). Baixe sempre por aqui.
2. Coloque o arquivo numa pasta sua, como Documentos, e abra. Não precisa instalar.
3. Se aparecer "O Windows protegeu o computador", é porque o app não tem assinatura digital paga. Clique em **Mais informações → Executar assim mesmo**.
4. Entre em cada conta pelas abas **Conta 1** a **Conta 4**, com o login normal do jogo.

Entrar numa conta aqui pode derrubar a sessão dela em outro lugar: use cada conta em um lugar só.

## Quanto tempo falta para o nível

1. Deixe a conta farmando uns 15 minutos, para o app medir seu exp/h. Antes disso ele mostra o medidor do próprio jogo.
2. Clique em **Análise**, no topo da janela, e escolha a conta na barra que fica fixa.
3. Digite o nível alvo: a tabela mostra a exp que falta e o tempo estimado de cada herói da equipe.

## Quantos níveis um food dá

Na **Análise**, use o **Simulador de food**:

1. Escolha o herói principal. Para o herói de outra pessoa, escolha **Outro herói** e coloque a raridade e o nível.
2. Coloque os foods: raridade, nível, quantidade e pergaminho (20, 30, 50 ou 80%).
3. O app mostra o nível final, os níveis ganhos, os pergaminhos necessários e o tempo para farmar cada food no ritmo da conta.

É só uma calculadora: nada muda no jogo. O tempo é uma estimativa. Celestial e Divino ainda não foram liberados no jogo, então a exp deles pode mudar.

## Atualizações

O app procura versão nova sozinho, baixa daqui, confere o arquivo (SHA-256) e reinicia com aviso.

## Privacidade

- O app só lê o jogo: não clica em nada, não automatiza e não altera o save.
- Não tem servidor e não envia seus dados a ninguém. Ele só acessa o jogo, o login do jogo (Google/Firebase) e o GitHub, para atualizar.
- O login é feito na página do próprio jogo. O app não lê nem guarda sua senha.
- Logins e medições ficam só no seu PC, em `%APPDATA%\Valor Prime`. **Nunca envie essa pasta a ninguém**: quem tiver os arquivos pode conseguir entrar nas suas contas.
- Para sair de uma conta e apagar o login dela do app, use **Remover** no menu da conta.
