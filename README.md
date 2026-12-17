# Cria RJ — Central de Notícias

Portal web independente de manchetes e ofertas, com identidade carioca e foco no Rio de Janeiro e no Brasil. Projeto de desenvolvimento de Lucas Sousa.

**Acesso:** [Central de Notícias](https://lucas-sousa-dev.github.io/cria-rj/)  
**Documentação operacional:** [FONTES_E_OPERACAO.md](FONTES_E_OPERACAO.md)

## Implementado

- Interface responsiva em formato de jornal digital.
- Editorias: Rio de Janeiro, Brasil, Política, Esportes, Economia, Saúde e Bem-estar, Mundo, Tecnologia e Fofocas & Famosos.
- Manchetes com veículo, data e link para a fonte; leitura interna de referência com acesso à publicação original.
- Coleta de metadados RSS por Python e GitHub Actions, programada a cada 30 minutos.
- Leitura de `noticias.json` ao abrir o site e novamente a cada 30 minutos enquanto aberto.
- Vitrine de ofertas de afiliados do Mercado Livre com identificação de publicidade, filtros e links externos.
- Rascunhos locais no navegador, acessíveis pelo rodapé. Não são publicados aos visitantes nem sincronizados.

O portal está publicado no GitHub Pages. O histórico registra coleta e implantação bem-sucedidas em 17/12/2026. A frequência de execução não é garantida; atraso, indisponibilidade de fontes e repetição de manchetes são possíveis.

## Arquitetura

| Arquivo | Função |
| --- | --- |
| `index.html` | Interface, editorias, vitrine e rascunhos |
| `scripts/atualizar_noticias.py` | Coleta, validação básica, deduplicação e organização de metadados |
| `noticias.json` | Até 180 manchetes organizadas pelo coletor |
| `.github/workflows/atualizar-noticias.yml` | Coleta automática e publicação do JSON no GitHub |
| [FONTES_E_OPERACAO.md](FONTES_E_OPERACAO.md) | Fontes, operação e transparência |

HTML, CSS e JavaScript sem framework; Python 3.12 e biblioteca padrão no workflow; GitHub Actions e GitHub Pages. A coleta ocorre no GitHub, não no navegador.

## Executar localmente

Na raiz do projeto, com Python 3:

```bash
python -m http.server 8000
```

Abra `http://localhost:8000`. Para atualizar o JSON localmente, execute `python scripts/atualizar_noticias.py` com internet disponível; isso altera o arquivo de manchetes. No GitHub, o workflow também pode ser disparado manualmente.

## Limitações e transparência

- O coletor seleciona metadados de feeds, não realiza apuração jornalística nem verificação independente dos fatos.
- Links do Google Notícias podem abrir um intermediário; categorias automáticas podem estar incorretas.
- Não há painel administrativo de publicação autenticado, backend de usuários ou republicação automática de reportagens integrais.
- O catálogo de ofertas do portal é mantido no próprio HTML: o projeto [Central de Achados](https://github.com/lucas-sousa-dev/central-de-achados) ainda não compartilha automaticamente esse catálogo.
- Preços e condições dependem das lojas parceiras; a compra é concluída fora do portal.
- Imagens externas exigem autorização apropriada; não há garantia de disponibilidade ou licença de conteúdo de terceiros.

## Próximas etapas

Melhorar curadoria e classificação, monitorar a idade das manchetes e os erros de coleta, avaliar integração compartilhada de ofertas e criar painel autenticado de publicação. Não há garantia de atualização em tempo real.

## Manutenção da documentação

Atualize o `README.md` e o [CHANGELOG.md](CHANGELOG.md) no mesmo commit ou pull request de cada mudança relevante. Diferencie o que está implementado, o que foi testado e o que permanece planejado. Não anuncie funcionalidades pendentes, não exponha credenciais e não crie uma versão de aplicativo apenas por revisar documentação.
