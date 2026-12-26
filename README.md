# Munnin Arq

Programa de modelagem de arquitetura (BIM) em português, para Windows e Linux. Desenhe paredes, portas, janelas, pisos e telhados e veja plantas, cortes, fachadas e 3D realista do mesmo projeto. O que muda em uma vista muda em todas.

**Versão de teste.** Ainda faltam recursos e pode haver erros: guarde cópias dos seus projetos. O nome é provisório.

![Sala da casa de exemplo em foto realista feita no programa](imagens/foto-sala.jpg)

## Baixar

| Seu computador | Versão | Arquivo | Tamanho |
|---|---|---|---|
| **Windows 10 ou 11** (64 bits) | 0.1.6 | [MunninArq-Setup-0.1.6.exe](https://github.com/Leonw47/munnin-arq-download/releases/download/v0.1.6/MunninArq-Setup-0.1.6.exe) | 263 MB |
| **Ubuntu, Linux Mint ou Debian** (64 bits) | 0.1.3 | [MunninArq-0.1.3.deb](https://github.com/Leonw47/munnin-arq-download/releases/download/v0.1.3/MunninArq-0.1.3.deb) | 239 MB |
| **Outros Linux** (64 bits) | 0.1.3 | [MunninArq-0.1.3.AppImage](https://github.com/Leonw47/munnin-arq-download/releases/download/v0.1.3/MunninArq-0.1.3.AppImage) | 260 MB |

O programa não pede conta e não envia seus projetos pela internet. Por enquanto, as novidades saem só para Windows.

**Novo no Windows desde a 0.1.4:**

- Tela inicial com modelos de projeto, recentes e importação, e menu Arquivo como no Revit.
- Abre arquivos do SketchUp (`.skp`) e, em parte, do Revit (`.rvt`), sem precisar desses programas.
- Abre outros modelos 3D, com texturas, e salva em DAE, GLB, OBJ e STL.
- Biblioteca com fotos e busca: 161 peças. O que você importa também fica guardado nela.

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
- Arquivos do SketchUp e modelos 3D, como projeto inteiro ou como peça para colocar.

![Tela inicial](imagens/inicio.jpg)

![Planta da casa de exemplo no programa](imagens/planta.jpg)

![Vista realista ao vivo](imagens/vista-realista.jpg)

![Biblioteca de componentes](imagens/biblioteca.jpg)

## Formatos no Windows (0.1.6)

| Formato | Abre | Salva |
|---|---|---|
| `.marq` (próprio) | sim | sim |
| IFC 2x3 e IFC 4 | sim | sim |
| DXF | sim, como fundo | sim |
| `.rvt` (Revit) | em parte, em teste | não |
| `.skp` (SketchUp) | sim, em teste | não; salve em `.dae` |
| DAE, GLB, OBJ, STL | sim | sim |
| KMZ, GLTF, FBX, 3DS, PLY | sim | não |
| PDF, SVG, PNG, CSV | não | sim |

**Sobre o `.rvt`:** costumam vir paredes, pisos e ambientes; portas e janelas, só em alguns arquivos. Móveis, telhados, escadas, cotas e folhas costumam faltar. O teste foi feito com arquivos do Revit 2026 e 2027. Para trazer o projeto completo, exporte em IFC pelo Revit e abra o IFC aqui.

**Sobre o `.skp`:** vem como geometria, com grupos, componentes, cores e texturas. Até agora, só testamos com arquivos criados por nós, ainda não com um salvo pelo SketchUp. Se o seu sair diferente, conte em [Issues](https://github.com/Leonw47/munnin-arq-download/issues).

A versão para Linux (0.1.3) abre `.marq`, IFC e DXF.

## O que ainda falta

- Criar famílias próprias, rampas, fases, grupos, vínculos entre arquivos e trabalho em equipe.
- No Linux, os testes foram feitos sem placa de vídeo. A foto realista ainda não foi conferida até o fim nesse sistema.

## Encontrou um problema?

Conte em [Issues](https://github.com/Leonw47/munnin-arq-download/issues), dizendo o que você fez, o que esperava e o sistema que usa. Esse espaço é público: não anexe projeto de cliente.

---

Você pode baixar e usar de graça durante o período de testes, e os projetos que fizer são seus. A licença definitiva ainda será definida. As bibliotecas e os modelos de terceiros seguem as próprias licenças, que acompanham o programa.

Revit é marca da Autodesk, SketchUp é marca da Trimble, e Archicad é marca da Graphisoft. O Munnin Arq não tem vínculo com essas empresas.
