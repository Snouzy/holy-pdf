---
section: guides
lang: pt-br
topics: [browser-processing, privacy, repair]
slug: como-reparar-pdf-corrompido
title: "Como reparar PDF corrompido: guia prático"
description: "Aprenda como reparar um PDF corrompido, identificar o tipo de falha, recuperar o que ainda está legível e verificar a cópia antes de usá-la."
h1: Como reparar um PDF corrompido
author: Mathias
image: /articles/repair-pdf/holy-pdf-repair-ui-pt-br-desktop.webp
lead: Tente reconstruir o arquivo, confira quantas páginas ainda podem ser lidas e valide a nova cópia. Dados que desapareceram do PDF não podem ser recriados.
published: 2026-11-30
---

Para tentar reparar um PDF corrompido, abra [Reparar PDF](/pt-br/reparar-pdf) e escolha o arquivo. O Holy PDF reconstrói o que ainda consegue ler durante a abertura. Confira o número de páginas da cópia reconstruída, selecione **Reparar o PDF**, baixe o arquivo e verifique todas as páginas.

O reparo pode reconstruir estruturas internas do PDF e aproveitar o conteúdo que ainda está legível. Ele não recupera bytes que nunca chegaram ao arquivo nem páginas que foram apagadas ou cortadas. Por isso, mantenha o original e trate a cópia reparada como um arquivo que ainda precisa ser conferido.

<figure class="article-visual article-visual--hero">
  <picture>
    <source media="(max-width: 40rem)" srcset="/articles/repair-pdf/holy-pdf-repair-ui-pt-br-mobile.webp" width="390" height="450" />
    <img src="/articles/repair-pdf/holy-pdf-repair-ui-pt-br-desktop.webp" alt="Interface em português do Holy PDF após ler três páginas de um PDF sintético danificado" width="960" height="521" loading="eager" decoding="async" />
  </picture>
  <figcaption>A interface atual mostra as três páginas expostas pela cópia reconstruída de um documento de teste sintético.</figcaption>
</figure>

## Diagnóstico rápido: vale tentar reparar?

Siga esta árvore de decisão antes de começar:

1. **O arquivo tem 0 byte ou o download não terminou?** Baixe o PDF novamente na fonte. Se os dados não estão no arquivo, nenhuma ferramenta consegue recriá-los.
2. **O PDF não abre ou aparece como danificado em diferentes leitores?** Tente o reparo. Uma tabela interna ausente, referências quebradas ou um fim de arquivo incompleto podem impedir a abertura mesmo quando parte das páginas ainda existe.
3. **O PDF abre em um leitor, mas falha em outro?** O reparo também pode ajudar porque cria uma nova cópia com a estrutura reescrita. Mesmo um arquivo saudável é reescrito; a ferramenta não informa se havia um defeito real.
4. **O PDF pede senha para abrir?** Você precisa saber a senha. A cópia reparada mantém a mesma proteção por senha.
5. **O arquivo tem assinatura digital com certificado?** Não prossiga: o Holy PDF recusa PDFs assinados porque qualquer reescrita invalidaria a assinatura.
6. **Faltam páginas no próprio arquivo?** Procure outra cópia, o anexo original ou um novo download. O reparo só preserva o que ainda pode ser lido.

Se o documento for importante, faça primeiro uma cópia do arquivo danificado e trabalhe nela. Não substitua a única versão que você tem.

## Como reparar um PDF corrompido, passo a passo

1. Abra [Reparar PDF](/pt-br/reparar-pdf).
2. Selecione **Escolha arquivos PDF** ou solte o arquivo na área indicada.
3. Durante a abertura, a tela mostra **Recompondo as páginas…**. Quando o cartão aparecer, confira o nome, o tamanho e a contagem exibida como **1 página** ou **N páginas**. Esse número pertence à cópia que acabou de ser reconstruída.
4. Se o arquivo for protegido, aparecerá **Este PDF é protegido por senha.** Digite a senha no campo **Senha** e selecione **Abrir**. Se ela estiver incorreta, a interface mostrará **Senha errada.**
5. Selecione **Reparar o PDF** para obter essa cópia.
6. No resultado, selecione **Baixar o PDF**. Use **Ver** para abrir a cópia na própria página ou **Reparar outro PDF** para recomeçar.

A ferramenta cria outra cópia; ela não conserta o arquivo original no lugar. Guarde os dois até terminar a verificação.

O processamento acontece no navegador, no seu dispositivo. O PDF não é enviado ao Holy PDF. Para entender esse modelo, leia [Seus PDFs ficam no seu dispositivo](/pt-br/blog/seus-pdfs-ficam-no-seu-dispositivo).

## O que acontece durante o reparo

Durante a abertura, o Holy PDF usa primeiro o qpdf para reler o arquivo e reconstruir sua estrutura. Esse processo pode recuperar PDFs truncados e arquivos que perderam a tabela de referências usada para localizar seus objetos internos.

Se o qpdf não conseguir ler o documento, a ferramenta tenta uma segunda rota: o PDFium abre o que for possível e grava uma nova cópia. Se nenhum dos dois mecanismos conseguir ler ao menos uma página, a interface informa: **Este PDF está muito danificado: nada nele pode ser lido.**

Essa ordem explica por que o resultado varia de um arquivo para outro. Em alguns casos, todas as páginas ainda estão presentes e apenas a estrutura final está quebrada. Em outros, o arquivo terminou no meio de uma página ou antes das páginas finais; nesse caso, a parte ausente não volta.

A documentação do qpdf descreve o programa como uma ferramenta de transformações estruturais que preservam o conteúdo. Ao ler e escrever um PDF, ele pode reorganizar a estrutura e remover objetos órfãos. Isso não equivale a reconstruir conteúdo inexistente.

## Como verificar a cópia reparada

Não considere o trabalho concluído só porque o arquivo baixou ou abriu. Faça esta conferência:

1. **Compare a contagem de páginas.** Verifique o número mostrado pela ferramenta e compare com a quantidade esperada. Se você sabe que o documento tinha 12 páginas e a cópia tem 9, procure outra fonte para as três restantes.
2. **Abra em outro leitor.** Teste a cópia no navegador e no programa em que você pretende usá-la.
3. **Confira a primeira, a última e páginas do meio.** Procure páginas em branco, conteúdo cortado, imagens ausentes e texto ilegível.
4. **Teste os elementos importantes.** Pesquise uma palavra, selecione texto e abra links ou campos de formulário se eles forem necessários ao seu fluxo.
5. **No PDF protegido, feche e abra de novo.** A cópia deve continuar pedindo a senha conhecida.
6. **Mantenha o original.** Só descarte uma versão depois de confirmar que a cópia contém tudo de que você precisa.

Se o PDF ainda falhar, tente obter o arquivo novamente. Para um anexo, peça um novo envio. Para um download, volte à página de origem e baixe outra cópia em uma conexão estável. Para um documento exportado por um sistema, gere o PDF outra vez a partir da fonte.

## Limitações importantes

- **Nem todo PDF pode ser reparado.** Se qpdf e PDFium não conseguirem ler o arquivo, nenhuma cópia será criada.
- **Dados ausentes não retornam.** Bytes perdidos, páginas cortadas e objetos apagados não podem ser inventados pelo reparo.
- **A cópia pode continuar incompleta.** Um arquivo truncado pode conter as primeiras páginas e perder as últimas.
- **A contagem de páginas é um diagnóstico, não uma garantia de integridade.** Uma página reconhecida ainda pode ter conteúdo incompleto.
- **PDFs protegidos exigem a senha conhecida.** A cópia reparada mantém essa proteção e deve abrir novamente com a mesma senha.
- **PDFs protegidos que perderam o final podem ser irrecuperáveis.** Sem a estrutura de criptografia completa, a ferramenta recusa o arquivo em vez de devolver páginas em branco.
- **PDFs com assinatura digital são recusados.** A mensagem exibida é **Este PDF já contém uma assinatura digital e não pode ser alterado aqui.** Peça uma nova via ao emissor.
- **Arquivos saudáveis também são reescritos.** O Holy PDF não faz um diagnóstico definitivo nem afirma que encontrou um defeito.

## Perguntas frequentes

### É possível reparar qualquer PDF corrompido?

Não. A ferramenta tenta reconstruir a estrutura e preservar os dados legíveis, mas não há garantia para todos os arquivos. Se nenhuma página puder ser lida, o reparo é interrompido.

### Como reparar um PDF que não abre?

Primeiro, tente abri-lo em outro leitor e baixar o arquivo novamente. Se a mesma cópia continuar falhando, use [Reparar PDF](/pt-br/reparar-pdf), confira quantas páginas foram reconhecidas, crie a cópia e valide o resultado página por página.

### O reparo recupera páginas que sumiram?

Somente se os dados dessas páginas ainda estiverem dentro do arquivo e o problema for estrutural. Se o download terminou antes de receber as páginas ou se os bytes foram apagados, elas não podem ser recuperadas.

### A ferramenta altera o PDF original?

Não. Ela gera uma nova cópia reescrita. Mantenha o original enquanto confere o resultado.

### Posso reparar um PDF com senha?

Sim, desde que você saiba a senha e a estrutura de criptografia ainda esteja legível. Digite a senha em **Senha** e selecione **Abrir**. A cópia reparada continua protegida pela mesma senha.

### Posso reparar um PDF assinado digitalmente?

Não no Holy PDF. A ferramenta recusa o documento porque reescrever seus bytes invalidaria a assinatura digital. Solicite uma nova cópia à pessoa ou organização que assinou o arquivo.

### Por que o PDF abre, mas a ferramenta ainda cria outra cópia?

Porque a página de reparo reescreve também arquivos saudáveis. Ela não exibe um laudo dizendo se encontrou corrupção. Compare o resultado com o original e use a cópia apenas se ela passar na verificação.

### Meu arquivo é enviado para um servidor?

Não. A leitura, a reconstrução e a criação da cópia acontecem no navegador, no seu dispositivo.

## Fontes oficiais

- [Especificação pública da ferramenta Reparar PDF do Holy PDF](https://github.com/Snouzy/holy-pdf/blob/main/wiki/specs/2026-10-03-web-repair-design.md)
- [qpdf — visão geral e finalidade das transformações estruturais](https://qpdf.readthedocs.io/en/stable/overview.html)
- [qpdf — leitura, transformação e gravação de arquivos PDF](https://qpdf.readthedocs.io/en/stable/cli.html)
