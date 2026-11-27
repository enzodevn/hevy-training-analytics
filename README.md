# HEVY Training Analytics

Projeto de engenharia de dados para acompanhar treinos de musculação a partir da API do HEVY. O pipeline integra extração paginada, transformação tabular, armazenamento local em SQLite e visualização com Streamlit.

## Funcionalidades atuais

- Extração de sessões e séries da API com chave de acesso configurada localmente.
- Transformação de métricas com Pandas, incluindo carga, repetições e volume.
- Atualização transacional dos treinos e séries em SQLite.
- Dashboard com resumo de atividade, frequência semanal, volume e histórico por exercício.
- Sincronização manual e tentativa de atualização ao iniciar a interface.

## Estrutura

| Diretório | Responsabilidade |
| --- | --- |
| `app/` | Interface Streamlit e páginas analíticas |
| `src/etl/` | Extração, transformação e carga |
| `src/db/` | Esquema e inicialização SQLite |
| `src/queries/` | Consultas analíticas |
| `src/components/` | Componentes de interface e gráficos |
| `data/` | Dados de treino e resultados locais |

## Executar localmente

Use uma versão de Python compatível com as dependências fixadas no projeto.

```bash
python -m venv .venv
```

Ative o ambiente (Windows: `.venv\Scripts\activate`; Linux/macOS: `source .venv/bin/activate`).

```bash
python -m pip install -r requirements.txt
```

Crie um arquivo `.env` na raiz com `HEVY_API_KEY` preenchida localmente. Nunca publique a chave.

**Somente em uma instalação nova, sem banco de dados existente**, inicialize o esquema:

```bash
python src/db/init_db.py
```

O inicializador recria as tabelas. Não execute esse passo sobre um banco que contenha dados a preservar.

```bash
python src/pipeline.py
python -m streamlit run app/Home.py
```

A execução do pipeline requer acesso à API e conexão de rede. O dashboard utiliza o banco local e pode tentar sincronizar os dados ao abrir.

## Privacidade e limites

Os registros de treino incluem métricas pessoais, horários e identificadores. Mantenha os dados e as credenciais sob acesso restrito. Use dados fictícios em demonstrações públicas e revise os arquivos versionados antes de publicar o repositório. A versão atual preserva os arquivos de dados existentes.

O projeto é um laboratório de engenharia de dados, não um sistema de aconselhamento médico ou de prescrição de exercícios.
