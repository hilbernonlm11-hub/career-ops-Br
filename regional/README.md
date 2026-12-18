# Career-Ops BR — engenharia industrial na região de Ribeirão Preto

Modelo regional genérico, sem dados do candidato. Não contém currículo, contatos, documentos, credenciais ou histórico de candidaturas.

## Instalação local (Windows / Codex)
1. Instale Git, Node.js 22.19+ e Codex CLI, caso ainda não estejam disponíveis.
2. Clone este repositório na branch `config/engenharia-ribeirao-regiao`.
3. Revise o código e execute `npm install` conforme a documentação oficial.
4. Copie `regional/portals.engenharia-ribeirao.example.yml` para `portals.yml` apenas se não existir; se existir, integre sem sobrescrever.
5. Preencha `cv.md`, `config/profile.yml` e `modes/_custom.md` localmente. Não faça git add -f desses arquivos.
6. Execute `node doctor.mjs`, `npm run validate:portals`, `node scan.mjs --dry-run`. Só após verificar, execute `node scan.mjs`.
7. Abra `codex` na raiz e solicite a avaliação das vagas mais aderentes, com relatório em português brasileiro, sem candidaturas automáticas.

## Política regional
Primeiro Cravinhos e Ribeirão Preto (incluindo Bonfim Paulista); depois Sertãozinho, Serrana, Jardinópolis, Brodowski, São Simão, Dumont e demais municípios listados. Os municípios da segunda faixa são configuráveis: confirme distância e tempo reais de deslocamento. Sem localidade declarada, confirme no anúncio antes de avaliar. Fora dessa região só mediante decisão consciente do candidato. Consultorias e projetos PJ ficam em trilha separada de empregos.

## Triagem
Priorizar engenharia de segurança do trabalho, segurança de máquinas/NR-12 e engenharia mecânica industrial; segunda linha: projetos e manutenção, coordenação mediante comprovação de experiência, funções de analista/projetista só quando a remuneração e as atribuições justificarem. Verificar requisitos obrigatórios, vigência, localização, regime e fonte oficial. Não inventar qualificações, salários ou senioridade. Remuneração e regime não publicados = desconhecidos. Não enviar mensagens, currículos ou candidaturas sem decisão do candidato. Gupy via scanner; demais fontes por busca pública do agente; sem Map até autorização e sem APIs pagas. Não há garantia de cobertura integral.

Referências do projeto: [setup](../docs/SETUP.md), [Codex](../docs/CODEX.md), [provedores](../docs/SUPPORTED_JOB_BOARDS.md), [contrato de dados](../DATA_CONTRACT.md).
