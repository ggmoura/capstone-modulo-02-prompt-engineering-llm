# Modelo de dados: Kit de prompts para oficina mecânica

Este modelo descreve os dados fictícios usados para preencher e avaliar os prompts. Não implica persistência em banco de dados ou implementação de software.

## Entidades

### Caso de avaliação

Representa uma situação sintética da oficina usada como entrada para ambos os prompts.

- **Campos**: identificador do caso; descrição; dados do veículo estritamente necessários; data e quilometragem quando disponíveis; sintomas; observações de inspeção; dados ausentes ou conflitantes; cenário de recomendação.
- **Validações**: não incluir identificadores pessoais reais; não transformar informação ausente em valor padrão; assinalar divergências entre dados.
- **Relações**: contém zero ou mais itens de orçamento, registros de serviço e termos de garantia; é usado por execuções das duas versões de prompt.

### Prompt

Representa uma versão completa e reutilizável de instruções para o modelo.

- **Campos**: versão (não estruturada ou estruturada); texto; objetivo; papel (quando definido); campos de entrada; formato de saída esperado.
- **Validações**: a versão estruturada identifica explicitamente instrução, contexto, dados e formato de saída; os campos variáveis são claros; não há instrução para presumir dados ausentes.
- **Relações**: cada versão é aplicada a cada caso de avaliação em execuções independentes.

### Item de orçamento

Representa uma peça, serviço ou mão de obra cotada.

- **Campos**: descrição; categoria; quantidade; valor unitário, se fornecido; subtotal; origem do valor.
- **Validações**: valores calculados devem ser reproduzíveis a partir das entradas; valor não fornecido permanece identificado como ausente; zero não é usado para representar dado desconhecido.
- **Relações**: pertence a um caso e pode corresponder a um serviço proposto ou executado.

### Registro de serviço

Representa um trabalho proposto, aprovado, pendente ou concluído nos dados de avaliação.

- **Campos**: descrição; estado informado; data, se fornecida; observação relacionada; vínculo com itens do orçamento.
- **Validações**: o modelo não muda o estado informado nem marca serviço como concluído sem evidência de entrada.
- **Relações**: pertence a um caso; pode estar associado a termos de garantia de peça ou serviço.

### Termo de garantia

Representa condições de garantia informadas para uma peça ou um serviço.

- **Campos**: item coberto (peça ou serviço); prazo; início ou data de referência, se fornecidos; condições; fonte da informação.
- **Validações**: prazo e condições ausentes são explicitamente desconhecidos; garantias de peça e serviço permanecem separadas; nenhuma duração ou condição é inferida.
- **Relações**: vinculado ao item ou registro de serviço correspondente.

### Recomendação adicional

Representa um serviço adicional opcional ou a decisão de não recomendar serviço adicional.

- **Campos**: serviço sugerido, se houver; constatação que sustenta a sugestão; benefício ao cliente; preço e urgência somente se informados; decisão de recomendar ou não recomendar.
- **Validações**: uma sugestão requer constatação e benefício explícitos; preço e urgência não podem ser inventados; sem evidência suficiente, registrar ausência de recomendação justificada.
- **Relações**: vinculada ao caso e à observação que a fundamenta.

### Execução de prompt

Representa uma resposta obtida de uma versão de prompt para um caso.

- **Campos**: identificador; caso; versão de prompt; repetição; modelo usado; texto integral da saída; métricas de conformidade; observações; cálculos verificados.
- **Validações**: no mínimo três execuções independentes por versão e caso; entradas iguais para o par comparado; modelo mantido igual entre versões na comparação principal; nenhuma saída omitida da análise.
- **Relações**: associa um prompt a um caso; seus resultados alimentam a avaliação comparativa e a memória de cálculo.

## Estados e transições observáveis

- **Serviço**: usar somente o estado fornecido no caso (por exemplo, proposto, pendente ou concluído). A saída não pode inferir transições nem confirmar execução.
- **Garantia**: registrar prazo e condições como informados, ausentes ou conflitantes. A saída não calcula validade sem uma regra e dados suficientes no caso.
- **Recomendação**: classificar como justificada somente quando houver constatação e benefício explícitos; caso contrário, registrar que não há recomendação adicional sustentada pelos dados.
