# Munnin Arq

Programa de modelagem de arquitetura (BIM) em português, para Windows e Linux. Desenhe paredes, portas, janelas, pisos e telhados e veja plantas, cortes, fachadas e 3D realista do mesmo projeto. O que muda em uma vista muda em todas.

**Versão de teste.** Ainda faltam recursos e pode haver erros: guarde cópias dos seus projetos. O nome é provisório.

![Sala da casa de exemplo em foto realista feita no programa](imagens/foto-sala.jpg)

## Baixar

| Seu computador | Versão | Arquivo | Tamanho |
|---|---|---|---|
| **Windows 10 ou 11** (64 bits) | 0.1.4 | [MunninArq-Setup-0.1.4.exe](https://github.com/Leonw47/munnin-arq-download/releases/download/v0.1.4/MunninArq-Setup-0.1.4.exe) | 260 MB |
| **Ubuntu, Linux Mint ou Debian** (64 bits) | 0.1.3 | [MunninArq-0.1.3.deb](https://github.com/Leonw47/munnin-arq-download/releases/download/v0.1.3/MunninArq-0.1.3.deb) | 239 MB |
| **Outros Linux** (64 bits) | 0.1.3 | [MunninArq-0.1.3.AppImage](https://github.com/Leonw47/munnin-arq-download/releases/download/v0.1.3/MunninArq-0.1.3.AppImage) | 260 MB |

O programa não pede conta e não envia seus projetos pela internet. Por enquanto, as novidades saem só para Windows.

**Novo na 0.1.4 (Windows):**

- Barra de carregamento: a vista realista e os projetos grandes em 3D só aparecem quando estão prontos para mexer.
- Modo econômico automático em computadores com até 16 GB de memória. Dá para mudar em Gerenciar › Opções.
- Nomes, painéis e ordem dos botões seguem o Revit em português.

Para atualizar, instale por cima da versão antiga.

## Instalar

**Windows:** abra o arquivo baixado e siga o assistente. Ele cria um atalho na área de trabalho e no menu Iniciar. O instalador ainda não tem assinatura digital, então o Windows pode mostrar uma tela azul de aviso. Se você baixou desta página, clique em **Mais informações** e depois em **Executar assim mesmo**.

**Ubuntu, Mint e Debian:** abra o `.deb` com dois cliques e clique em instalar. Pelo terminal, na pasta do arquivo:

```bash
sudo apt install ./MunninArq-0.1.3.deb
```

**Outros Linux:** nas propriedades do `.AppImage`, permita executar como programa e abra com dois cliques.

## O que ele faz

- Paredes, portas, janelas, pisos, forros, telhados, escadas, guarda-corpos, pilares e vigas.
- Plantas, cortes, fachadas, cotas, quadro de áreas e folhas prontas para imprimir na escala certa.
- Vista realista que você edita enquanto anda pela casa, com sol, móveis e jardim, e foto realista.
- Projetos do Revit e do Archicad exportados em IFC: paredes, portas, janelas e pisos entram editáveis.

![Planta da casa de exemplo no programa](imagens/planta.jpg)

![Vista realista ao vivo](imagens/vista-realista.jpg)

| Formato | Abre | Salva |
|---|---|---|
| `.marq` (próprio) | sim | sim |
| IFC 2x3 e IFC 4 | sim | sim |
| DXF | sim, como fundo | sim |
| `.rvt` (Revit) | só dados e prévia; para trabalhar nele, exporte em IFC | não |
| PDF, SVG, PNG, CSV, GLB, OBJ, STL | não | sim |

## O que ainda falta

- Criar famílias próprias, rampas, fases, grupos, vínculos entre arquivos e trabalho em equipe.
- No Linux, os testes foram feitos sem placa de vídeo. A foto realista ainda não foi conferida até o fim nesse sistema.

## Encontrou um problema?

Conte em [Issues](https://github.com/Leonw47/munnin-arq-download/issues), dizendo o que você fez, o que esperava e o sistema que usa. Esse espaço é público: não anexe projeto de cliente.

---

Você pode baixar e usar de graça durante o período de testes, e os projetos que fizer são seus. A licença definitiva ainda será definida. As bibliotecas e os modelos de terceiros seguem as próprias licenças, que acompanham o programa.

Revit é marca da Autodesk, e Archicad é marca da Graphisoft. O Munnin Arq não tem vínculo com essas empresas.
