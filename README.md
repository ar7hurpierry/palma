# Palma

**Python · WebSocket · PWA · Java (Android) · Cloudflare Workers**

Controle o PC pelo celular, sem sair da cama. Mouse, teclado, volume, música, a tela do computador em tempo real, arquivos e energia, tudo pelo iPhone ou Android, na rede de casa.

![Palma](imagens/capa.jpg)

Comecei o Palma porque queria usar o PC deitado e os apps que existiam eram feios, cheios de anúncio ou pediam conta em servidor de terceiros. A ideia era algo que instala com dois cliques no Windows, aparece um QR code, você lê com o celular e pronto.

![Telas do Palma](imagens/telas.png)

## O que ele faz

O celular vira um trackpad com os gestos que a gente já conhece: um dedo move o mouse, dois rolam, toque com dois dedos é o botão direito, três dedos para cima mostram todas as janelas. Tem teclado completo com atalhos e copiar/colar, controle de volume e da música que está tocando (com capa e nome da faixa), a tela do PC ao vivo com zoom e clique direto no ponto tocado, um gerenciador de arquivos para mandar e baixar coisas entre o celular e o computador, e os botões de desligar, reiniciar, hibernar e apagar o monitor.

Ele abre sozinho junto com o Windows e fica no canto do relógio.

## Como funciona

São três partes.

No PC roda um servidor em Python (aiohttp) que fala com o celular por WebSocket. Tudo o que mexe no Windows fica num módulo separado que chama a API do sistema direto via ctypes (`SendInput` para mouse e teclado, enumeração de monitores, energia), mais pycaw para o volume e a API de mídia do Windows (WinRT) para saber o que está tocando. A captura de tela usa mss e manda os quadros comprimidos.

O app do celular é o próprio PC que entrega: uma página em HTML, CSS e JavaScript puro, sem framework, que o iPhone instala na tela de início como PWA. No Android fiz um app pequeno em Java que procura o PC na rede sozinho e abre a mesma interface.

O site de download roda num Cloudflare Worker e conta quantas pessoas diferentes baixaram sem guardar o IP de ninguém: ele combina a rede e o navegador, passa por um HMAC com um segredo aleatório e guarda só o resultado.

## Segurança

Como o Palma controla o computador inteiro, gastei bastante tempo nessa parte. O pareamento usa um código de seis dígitos que só vale enquanto a janela de conexão está aberta no PC; depois de cinco erros o código muda e fica bloqueado por 30 segundos. Cada celular pareado recebe um token aleatório, e o PC guarda só o hash dele. O servidor recusa qualquer conexão que não venha da rede local e confere o cabeçalho `Host`, o que impede que um site aberto no navegador tente falar com ele (DNS rebinding). Dá para desconectar todos os aparelhos pelo ícone do relógio.

A limitação que eu deixo clara para quem usa: a conexão na rede local não é criptografada, então o Palma é para a rede de casa, não para Wi-Fi público. Resolver isso sem obrigar o usuário a instalar certificado é o que quero atacar em seguida.

## Situação

Funcionando no Windows com iPhone e Android, com o site de download pronto. O código é privado porque pretendo lançar o Palma como produto. Se você está avaliando meu trabalho e quer ver o código, me chame que eu libero o acesso.

Arthur Pierry Costa · Ciência da Computação, Centro Universitário Dom Helder Câmara (BH) · arthurpierry78@gmail.com
