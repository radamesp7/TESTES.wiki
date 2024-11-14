```mermaid
flowchart TD
    A[Início] --> B[Planejamento de Departamentos a serem Elaborados PO's]
    B --> C[Contato com o Departamento e Agendamento de Reunião]
    C --> D[Participantes: Responsável pelo Procedimento, Equipe de Consultoria, Consultor Externo]
    D --> E[Discussão das Rotinas e Desenvolvimento do Fluxo]
    E --> F[Identificação de Melhores Caminhos e Otimização de Tempo]
    F --> G[Definição dos Códigos e PO's a serem Desenvolvidos]
    G --> H[Definição de Datas de Entrega]
    H --> I[Envio do Fluxo e PO's por E-mail para o Responsável]
    I --> J[Leitura e Verificação de Imagens e Caminhos Faltantes]
    J --> K{PO Completo?}
    
    K -- Sim --> M[Encaminhar para Homologação do Gerente]
    K -- Não --> L[Retorno ao Setor para Ajustes]
    L --> J
    
    M --> N[Gerente Homologa e Insere Data no Documento]
    N --> O[Disponibilização do Material na Intranet]
    O --> P[Fim]
