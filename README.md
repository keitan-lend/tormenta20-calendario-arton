# Calendário de Arton — Tormenta20

**O tempo passa. As estações mudam. Vitália segue seu ciclo. E ninguém sabe quando Nimb resolverá interferir.**

Traga o calendário de Arton para dentro do Foundry VTT!

O **Calendário de Arton** adiciona um calendário artoniano completo, relógio e ciclo lunar ao seu mundo de Tormenta20. Acompanhe a data e a hora da campanha, consulte os acontecimentos importantes da história de Arton e deixe o próprio Foundry controlar a passagem do tempo.

Tudo isso em um módulo independente, desenvolvido especialmente para Tormenta20, **sem depender do Seasons & Stars ou de qualquer outro módulo de calendário**.

---

## 📅 O que o módulo oferece?

- **Calendário de Arton:** meses, dias da semana e datas especiais conforme o Livro Básico de Tormenta20.
- **Relógio integrado ao Foundry:** o calendário acompanha automaticamente o tempo do mundo.
- **Dias de Nimb:** quantidade e distribuição imprevisíveis, sorteadas individualmente para cada ano.
- **Ciclo lunar de Vitália:** acompanhe as fases Escudo, Foice, Treva e Arco.
- **Eventos e crônicas:** datas importantes já cadastradas, com possibilidade de adicionar acontecimentos próprios.
- **Widget flutuante:** data, horário e informações do calendário sempre acessíveis durante a sessão.
- **Ferramentas do Mestre:** ajuste datas, avance ou retroceda o tempo, gerencie eventos e controle o que os jogadores podem consultar.
- **Controle narrativo:** o Mestre pode ocultar acontecimentos específicos ou até mesmo esconder o calendário dos jogadores.

---

## ⏳ Como funciona o tempo?

O módulo utiliza o `worldTime` do próprio Foundry VTT para calcular a data e a hora em Arton.

Isso significa que o calendário acompanha o tempo avançado por outras ferramentas e módulos, incluindo ações de combate, descanso e os controles de tempo do Foundry.

Não é necessário atualizar a data manualmente a cada sessão.

### Widget flutuante

Um pequeno calendário fica disponível na tela para todos os usuários conectados.

Ele pode ser arrastado para qualquer posição e recolhido quando não estiver sendo utilizado. Cada jogador tem sua própria posição salva.

O widget apresenta as informações essenciais da data atual e permite abrir a janela completa do calendário.

Você também pode mostrar ou esconder o widget pelo ícone de calendário nos controles de cena ou pelo comando de chat:

`/t20cal`

### Calendário completo

A janela do calendário permite consultar os meses, dias, eventos e crônicas de Arton.

- Navegue entre os meses e anos.
- Consulte os dias especiais.
- Identifique datas que possuem eventos cadastrados.
- Visualize os Dias de Nimb do ano.
- Clique em uma data para avançar o relógio do mundo até ela, preservando a hora atual.

---

## 🎲 Os imprevisíveis Dias de Nimb

Nimb não segue calendários convencionais. E, naturalmente, seu calendário também não poderia ser previsível!

A cada ano, são sorteados automaticamente entre **2 e 8 Dias de Nimb**. Cada um deles recebe seu próprio mês de inserção, podendo ficar concentrado em um único mês ou distribuído ao longo do ano.

Algumas particularidades:

- Dias de Nimb não possuem dia da semana.
- Eles não fazem parte do ciclo normal de sete dias.
- A posição dos Dias de Nimb de um ano futuro não é revelada antecipadamente.
- Quando o calendário precisa resolver um ano pela primeira vez, a distribuição é sorteada e armazenada.
- O Mestre pode sortear novamente os Dias de Nimb de um ano específico pelas ferramentas do calendário.

Assim, até mesmo o Mestre pode ser surpreendido pelas vontades de Nimb!

---

## 🌙 Vitália e seu ciclo lunar

O calendário acompanha o ciclo de Vitália, a lua de Arton, com quatro fases:

- **Escudo**
- **Foice**
- **Treva**
- **Arco**

Seu ciclo possui 29 dias corridos e funciona independentemente dos Dias de Nimb.

A exibição das fases lunares pode ser habilitada ou desabilitada nas configurações do módulo.

---

## 📜 Eventos e crônicas de Arton

O calendário já vem com datas especiais do Livro Básico e acontecimentos históricos de Arton.

Também inclui crônicas que abrangem o período de 1420 a 1425, contemplando acontecimentos como a ascensão de Aharadak, a Supremacia Purista, Aslothia e a reconstrução do Reinado sob Shivara Sharpblade.

O Mestre pode adicionar eventos e crônicas próprios para registrar acontecimentos importantes da campanha.

### Eventos oficiais e personalizados

Os eventos e crônicas oficiais vêm protegidos contra edição e exclusão por padrão. Eles podem ser ocultados dos jogadores, mas permanecem preservados.

Se sua campanha modifica os acontecimentos oficiais de Arton, existe uma configuração para permitir editar e excluir esses registros.

O botão **Restaurar canônicos** permite recuperar os registros oficiais originais, sem alterar os eventos personalizados.

### Controle de visibilidade

Cada evento ou crônica possui um controle de visibilidade.

O Mestre pode ocultar acontecimentos específicos e revelá-los somente quando fizer sentido para a narrativa.

Quando um evento está oculto, os jogadores não veem sua descrição nem a indicação de que existe um acontecimento naquela data, caso seja o único evento do dia.

---

## 🎭 Controle narrativo do Mestre

Nem sempre os personagens sabem que dia é. Às vezes estão perdidos em uma masmorra, inconscientes ou simplesmente sem qualquer referência da passagem do tempo.

Para essas situações, o módulo permite ocultar o calendário dos jogadores.

O Mestre pode esconder o widget e a janela completa do calendário:

- De todos os jogadores.
- De jogadores específicos.

Quem estiver com o calendário oculto verá a mensagem:

*Você perdeu a noção do tempo...*

O Mestre continua tendo acesso normal às ferramentas e informações do calendário.

Quando o calendário for revelado novamente, os jogadores recuperam o acesso.

---

## 🛠️ Ferramentas do Mestre

Na janela completa do calendário, o Mestre encontra ferramentas para controlar a passagem do tempo e administrar as informações da campanha.

| Ferramenta | O que faz |
|---|---|
| **Calibrar data atual** | Define qual data artoniana corresponde ao momento atual do mundo. |
| **Definir hora atual** | Ajusta a hora e os minutos sem alterar o dia. |
| **Avançar / retroceder** | Altera o tempo em horas, dias ou anos. |
| **Rerrolar Dias de Nimb** | Sorteia novamente a quantidade e a distribuição dos Dias de Nimb de um ano. |
| **Restaurar canônicos** | Recupera eventos e crônicas oficiais originais. |
| **Ocultar calendário dos jogadores** | Esconde o calendário de todos ou de jogadores específicos. |

Essas ferramentas permitem adaptar o calendário ao ritmo da campanha, corrigir datas e controlar o que os personagens sabem sobre o mundo.

---

## ⚙️ Configurações

Acesse **Configurações → Configurar Módulos → Calendário de Arton**.

As principais opções são:

- **Ano artoniano padrão:** define o ano utilizado na calibração inicial do mundo.
- **Hora inicial:** define a hora e os minutos utilizados na primeira calibração.
- **Dia da semana inicial:** determina em qual dia da semana cai o primeiro dia de Caravana do ano de calibração.
- **Mostrar fase da lua:** controla a exibição de Vitália.

As configurações iniciais são utilizadas somente quando o módulo precisa calibrar o calendário pela primeira vez.

Depois disso, a data pode ser ajustada diretamente pela ferramenta **Calibrar data atual** na janela do calendário.

### Campanhas já em andamento

Não é necessário começar uma campanha do zero para utilizar o módulo.

Na primeira execução, o calendário utiliza o tempo atual do Foundry como referência e o associa ao ano, mês e dia iniciais configurados.

Se a data não corresponder à cronologia da sua campanha, basta utilizar **Calibrar data atual** para definir a data correta.

---

## 📦 Instalação

### Pelo Foundry VTT (recomendado)

1. Abra o Foundry VTT.
2. Acesse **Configurar e Instalar → Módulos de Complemento → Instalar Módulo**.
3. Cole o endereço abaixo no campo **URL do Manifesto**:

   `https://raw.githubusercontent.com/keitan-lend/tormenta20-calendario-arton/main/module.json`

4. Clique em **Instalar**.
5. Entre no mundo de Tormenta20.
6. Acesse **Configurar Partida → Gerenciar Módulos** e habilite o **Calendário de Arton**.

### Instalação manual

1. Acesse a página de [Releases](https://github.com/keitan-lend/tormenta20-calendario-arton/releases).
2. Baixe o arquivo `tormenta20-calendario-arton.zip` da versão desejada.
3. Extraia o conteúdo na pasta `Data/modules/tormenta20-calendario-arton`.
4. Reinicie o Foundry VTT.
5. Ative o módulo nas configurações do mundo.

---

## ℹ️ Compatibilidade e observações

- **Foundry VTT:** versão 13 ou superior; verificado na versão 14.
- **Sistema:** desenvolvido para Tormenta20.
- **Dependências:** nenhuma. Não utiliza Seasons & Stars nem outro framework de calendário.
- **Idioma:** Português (Brasil).

O módulo foi desenvolvido utilizando as APIs do Foundry VTT v13/v14. Como ainda podem existir diferenças de comportamento entre ambientes, recomenda-se testar a abertura do widget, o avanço do tempo e a criação de eventos após a instalação.

---

## 📚 Fontes e créditos

O calendário utiliza como referência o capítulo **Tempo & Calendário** do Livro Básico de Tormenta20 para os meses, dias da semana, Dias de Nimb e formato das horas.

As crônicas e acontecimentos históricos entre 1420 e 1425 utilizam o Atlas de Arton e materiais oficiais de campanhas e transmissões.

O ciclo lunar de Vitália foi incluído como referência adicional ao calendário artoniano.

A ideia inicial surgiu ao conhecer o pacote [Seasons & Stars — Tormenta20](https://github.com/Solemmbum/Seasons-And-Stars-Tormenta20), criado por Solemmbum. Entretanto, este módulo foi desenvolvido do zero, com código e estrutura de dados próprios, sem utilizar o Seasons & Stars ou seu código-fonte.

Projeto independente de fãs, sem vínculo com a Jambô Editora.

---

**Que os dias sejam favoráveis, que Vitália ilumine seus caminhos e que Nimb tenha outros planos para seus inimigos!**