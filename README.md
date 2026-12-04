# Cuidô · protótipo interativo

Protótipo navegável do **Cuidô**, app de suporte informativo e emocional para cuidadores de crianças em tratamento oncológico. Foi construído sobre o Design System do Cuidô (tokens, componentes e ilustrações) e simula o app em um aparelho de 390 × 844 px. No celular, ocupa a tela inteira.

> Todos os dados são fictícios e ficam só na memória do navegador: recarregar a página volta ao estado inicial.

## O que dá para testar

| Tela | Principais interações |
| --- | --- |
| **Início** | Troca rápida do paciente acompanhado, lembretes do dia com check, conteúdos com player e transcrição, alerta gerado pelo diário, resumo da jornada |
| **Diário** | Calendário semanal e mensal com indicador de registros, registros independentes do cuidador e da criança, humor, tags e anotação livre |
| **Jornada** | Mapa de ciclos (quimio e radio), eventos com ver, adicionar, editar e concluir, avanço de ciclo e gestão de ciclos |
| **Medicamentos** | Doses por dia com registro de tomada, seção "quando necessário", cadastro com 6 frequências e sugestão de horário que evita o sono |
| **Perfil** | Pacientes (com ciclos indicados de quimio e radio) e rede de apoio com permissões |

## Como rodar

O projeto é estático: não tem etapa de build.

```bash
# na pasta do projeto
python3 -m http.server 8000
# abra http://localhost:8000
```

Abrir o `index.html` direto pelo explorador de arquivos (`file://`) não funciona em todos os navegadores. Use um servidor local como o acima.

### Publicar no GitHub Pages

1. No repositório, vá em **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
3. Salve. Em alguns minutos o protótipo fica em `https://<usuário>.github.io/<repositório>/`.

O arquivo `.nojekyll` evita que o GitHub Pages processe o site com Jekyll.

## Estrutura

```
index.html                 app completo (estado, telas e estilos de composição)
ds/tokens.css              tokens do Design System Cuidô (cores, tipografia, espaços, raios, sombras)
ds/components/bundle.css   estilos dos componentes do DS
ds/components/bundle.js    componentes do DS expostos em window.Cuido
assets/ilustracoes/        mascotes e ilustrações de humor do DS
icons/                     ícones de ciclo (quimio e radio) e mascote do sol
```

### Dependências externas (via CDN)

- React 18.3.1 e React DOM 18.3.1 (cdnjs)
- htm 3.1.1 (jsDelivr), para escrever JSX sem compilação
- Nunito e DM Sans (Google Fonts, importadas pelo `bundle.css`)

## Observações

- O player dos conteúdos é uma prévia sem som. O tempo avança e o trecho da transcrição acompanha.
- Os textos dos conteúdos e os dados clínicos são exemplos para o protótipo e precisam de revisão da equipe de saúde antes de qualquer uso real.
- As animações respeitam a preferência "reduzir movimento" do sistema.
