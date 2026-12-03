[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# entity-sameas-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`entity-sameas-check` es una herramienta de línea de comandos gratuita y de
código abierto que audita el `sameAs` de las entidades Organization y Person
declaradas en el JSON-LD de una página. Comprueba si cada URL de perfil
todavía responde, señala URL duplicadas, con `http` y con parámetros de
seguimiento, contrasta los elementos de Wikidata mediante la API pública de
Wikidata y compara `name`, `url` y `@id` entre páginas.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

La herramienta imprime su informe en portugués de Brasil.

## De un vistazo

| | |
|---|---|
| Qué es | Verificador de sameAs y de consistencia de entidades en el JSON-LD en línea de comandos |
| Para quién es | Dueños de sitios que publican entidades Organization y Person en el JSON-LD, como el sitio de la empresa y el de su fundador |
| Problema que resuelve | La lista de sameAs se escribe una vez y se olvida mientras perfiles, cuentas e ítems de Wikidata cambian, y una misma entidad puede dividirse en dos @id |
| Qué verifica | Descubrimiento de entidades en el JSON-LD, higiene del sameAs (duplicadas, http, parámetros de seguimiento), estado de las URL de perfil, verificación en Wikidata, consistencia de name, url y @id entre páginas |
| Entrada | URL de una página en vivo, varias URL (`--urls`) o archivo HTML local |
| Salida | Informe en la terminal, JSON (`--json`), código de salida 1 ante ATENÇÃO o FAIL con `--strict` |
| Requisitos | Python 3.9+, requests |
| Dónde se ejecuta | Hace solicitudes HTTP a las URL de perfil y a la API pública de Wikidata, con modo `--offline` para archivos locales |
| Idioma del informe | Portugués de Brasil |
| Limitaciones | No ejecuta JavaScript, y el estado del perfil depende de cómo cada red trata las solicitudes automatizadas |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

`sameAs` es la forma en que un sitio indica a los buscadores y a los sistemas
de IA qué perfiles externos describen la misma entidad: la página de
LinkedIn, el elemento de Wikidata, el canal de YouTube. La lista suele
escribirse una vez y luego se olvida. Los perfiles cambian de nombre, las
cuentas se cierran, los elementos de Wikidata se fusionan o se eliminan, y el
JSON-LD sigue apuntando a ellos. La misma empresa también puede terminar
publicada con dos valores de `@id` distintos en dos páginas, lo que divide la
entidad en lugar de consolidarla. `entity-sameas-check` hace visible esa
desviación.

## Qué verifica

1. **Descubrimiento de entidades.** Lee cada bloque `application/ld+json`,
   incluidos `@graph` y arrays, y encuentra nodos Organization (Organization,
   LocalBusiness, ProfessionalService, Corporation y subtipos comunes) y
   nodos Person. Los nodos sin `@id` (autores de reseñas, editores citados)
   se omiten por defecto; `--todos` los incluye.
2. **Higiene del sameAs.** URL duplicadas (sin tener en cuenta el esquema ni
   la barra final), `http` en lugar de `https`, parámetros de seguimiento
   (`utm_*`, `fbclid`, `gclid`, `igshid` y otros) y URL mal formadas.
3. **¿Responde cada perfil?** Solicitud HEAD con GET como alternativa,
   siguiendo redirecciones. Resultado: OK, redirige (con la URL final),
   **no verificable por bot** (999, 401, 403 o un 429 persistente, típicos de
   LinkedIn, Instagram, Facebook y X), 4xx, 5xx, tiempo agotado o sin
   conexión. "No verificable" es una solicitud de revisión manual, no un
   error.
4. **Contraste con Wikidata.** Para URL `wikidata.org/wiki/Q...`, consulta
   `wbgetentities` e informa si el elemento existe, fue eliminado o fue
   redirigido (fusionado); si la etiqueta pt/en (o un alias) coincide con el
   `name` del nodo tras la normalización; si P856 (sitio web oficial) apunta
   al dominio del sitio; y qué otros perfiles del `sameAs` lista el elemento
   (reciprocidad parcial mediante un pequeño mapa de dominio a propiedad: X
   P2002, Facebook P2013, LinkedIn empresa P4264, LinkedIn persona P6634,
   Instagram P2003, YouTube P2397 y P11245, GitHub P2037).
5. **Coherencia entre páginas.** Con varias URL: el mismo `@id` con un
   `name` o `url` distinto, y el mismo `name` publicado con valores de `@id`
   diferentes.

## Requisitos

Python 3.9 o superior y la biblioteca `requests` (ver `requirements.txt`).

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/entity-sameas-check.git
cd entity-sameas-check
pip install -r requirements.txt
```

## Uso

**1. Audita una página en línea.**

```bash
python entity_sameas_check.py https://example.com/
```

**2. Compara varias páginas** (por ejemplo, el sitio de la empresa y el sitio
personal del fundador).

```bash
python entity_sameas_check.py --urls https://lucasferrazseo.com/ https://lucasferraz.com/
```

Una salida real de ese comando, ejecutado el 2026-09-28 y abreviada con
"..." (se eliminaron la mayoría de las líneas OK):

```
=== entity-sameas-check ===
  página   https://lucasferrazseo.com/: 1 bloco(s) JSON-LD, 21 nó(s) de entidade
  página   https://lucasferraz.com/: 1 bloco(s) JSON-LD, 7 nó(s) de entidade

[Organization] Lucas Ferraz SEO
  @id: https://lucasferrazseo.com/#organization
  url: https://lucasferrazseo.com/
  páginas: 2 | sameAs: 11
  INFO     https://www.crunchbase.com/organization/lucas-ferraz-seo  [não verificável por bot: HTTP 403: acesso negado ao robô; conferir no navegador]
  OK       https://www.linkedin.com/company/lucasferrazseo/  [OK: HTTP 200]
  ...

[Person] Lucas Ferraz
  @id: https://lucasferraz.com/#person
  url: https://lucasferraz.com/
  páginas: 1 | sameAs: 15
  OK       https://orcid.org/0009-0004-1265-7226  [OK: HTTP 200]
  INFO     https://www.linkedin.com/in/lucasferrazseo/  [não verificável por bot: HTTP 999: o site recusa robôs; conferir no navegador]
  INFO     https://deezer.com/show/1001118021  [redireciona: 301 -> https://www.deezer.com/br/show/1001118021 (considerar usar a URL final)]
  ...

Consistência entre páginas:
  ATENÇÃO  Organization "lucas ferraz seo" publicado com 2 @id diferentes: https://lucasferrazseo.com/#organization, https://lucasferrazseo.com/#psLucasFerraz
  ATENÇÃO  Person "lucas ferraz" publicado com 2 @id diferentes: https://lucasferraz.com/#person, https://lucasferrazseo.com/autor-lucas-ferraz/#personLucasFerraz

18 nó(s) sem @id omitido(s) (autor de avaliação, veículo citado e afins); use --todos para auditar também esses nós.

Resumo: 9 entidade(s) auditada(s) | ATENÇÃO 2 | FAIL 0 | 34 requisição(ões)
```

Las dos líneas ATENÇÃO (advertencia) son hallazgos reales en los propios
sitios del autor: la misma empresa y la misma persona publicadas con dos
valores de `@id` cada una.

**3. Audita un archivo HTML local sin acceso a la red.** La carpeta
`examples/` tiene una página ficticia con problemas plantados.

```bash
python entity_sameas_check.py examples/exemplo-entidade.html --offline
```

```
[Organization/ProfessionalService] Exemplo Consultoria
  @id: https://example.com/#organization
  url: https://example.com/
  páginas: 1 | sameAs: 4
  OK       https://www.linkedin.com/company/exemplo-consultoria/  [estrutura OK]
  ATENÇÃO  http://www.instagram.com/exemploconsultoria/  [usa http em vez de https]
  ATENÇÃO  https://www.facebook.com/exemploconsultoria?utm_source=site  [parâmetro de rastreio: utm_source]
  OK       https://www.linkedin.com/company/exemplo-consultoria  [estrutura OK]
  ATENÇÃO  sameAs duplicado (2x): https://www.linkedin.com/company/exemplo-consultoria/

[Person] Maria Exemplo / Maria E. Exemplo
  @id: https://example.com/#pessoa
  páginas: 1 | sameAs: 2
  OK       https://github.com/maria-exemplo  [estrutura OK]
  FAIL     example.com/maria  [URL malformada ou sem esquema http(s)]
  ATENÇÃO  mesmo @id com name diferente: "Maria Exemplo" em 1 página(s); "Maria E. Exemplo" em 1 página(s)

Resumo: 2 entidade(s) auditada(s) | ATENÇÃO 4 | FAIL 1 | 0 requisição(ões)
```

**4. Cómo se ve un elemento de Wikidata inexistente.** Una ejecución real
contra un `sameAs` que apunta a un elemento de Wikidata que no existe (la
misma salida aparece cuando un elemento fue eliminado):

```
  FAIL     https://www.wikidata.org/wiki/Q999999999  [Wikidata (ver abaixo)]
  FAIL     Wikidata Q999999999: item não existe (apagado ou id errado); remover do sameAs
```

Y contra un elemento sano, con reciprocidad parcial:

```
  OK       Wikidata Q95: rótulo bate com o name (mul: Google / en: Google)
  OK       Wikidata Q95: P856 aponta para about.google
  INFO     Wikidata Q95: lista 3 de 4 perfil(is) do sameAs; ausentes: LinkedIn (empresa) (P4264)
```

**5. Opciones.**

```bash
python entity_sameas_check.py https://example.com/ --json relatorio.json   # full report in JSON
python entity_sameas_check.py https://example.com/ --strict   # exit code 1 on ATENÇÃO or FAIL
python entity_sameas_check.py https://example.com/ --todos    # also audit nodes without @id
python entity_sameas_check.py https://example.com/ --sem-wikidata   # skip the Wikidata API
python entity_sameas_check.py https://example.com/ --delay 2 --timeout 20 --max-urls 30
```

La herramienta se identifica con el User-Agent
`entity-sameas-check/1.0 (+https://github.com/LucasFerrazSEO/entity-sameas-check)`,
espera `--delay` segundos entre solicitudes (por defecto 1.0), reintenta un
429 una vez tras esperar y comprueba como máximo `--max-urls` URL de perfil
por ejecución (por defecto 50).

## Preguntas frecuentes

**¿entity-sameas-check es gratuito?**
Sí. Es de código abierto con licencia MIT, sin registro y sin límite de uso.

**¿Por qué LinkedIn aparece como "não verificável por bot"?**
LinkedIn responde a las solicitudes automatizadas con el código 999, y varias
redes sociales responden con 403. El perfil puede estar perfectamente bien.
La herramienta lo informa como revisión manual en lugar de un falso error.

**¿Necesito una cuenta o una clave de API de Wikidata?**
No. La herramienta lee el endpoint público `wbgetentities`, que no requiere
clave. Envía un User-Agent identificable, como Wikimedia pide a los clientes
automatizados.

**¿Un informe limpio significa que tendré un Knowledge Panel o que la IA me citará?**
No, y ninguna herramienta puede prometerlo. El informe muestra si los datos
de tu entidad son coherentes y accesibles. Lo que los buscadores y los
sistemas de IA hagan con ellos depende de ellos.

**¿Lee el JSON-LD añadido por JavaScript?**
No. Lee el HTML tal como se sirve. Si tu schema se inyecta en el navegador,
guarda el DOM renderizado como archivo y pasa ese archivo.

## Limitaciones

La herramienta no ejecuta JavaScript. El estado de los perfiles depende de
cómo cada red trata las solicitudes automatizadas, así que un 200 en una
pantalla de inicio de sesión se sigue informando como OK. La reciprocidad
con Wikidata cubre solo las propiedades del mapa interno, y los formatos de
identificador varían (un handle de YouTube no es un ID de canal). La
comparación de nombres es una comparación exacta normalizada, así que una
razón social frente a un nombre comercial se marcará para revisión. Trata el
resultado como una lista de verificación, no como un veredicto.

## Metodología

La herramienta surge del mantenimiento rutinario de las entidades
Organization y Person de [lucasferrazseo.com](https://lucasferrazseo.com) y
[lucasferraz.com](https://lucasferraz.com), incluido un caso real de un
elemento de Wikidata eliminado que siguió listado en `sameAs` sin que nadie
lo notara. Aquí está generalizada para uso público, sin reglas específicas
de un sitio ni de un CMS.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é entidade?](https://lucasferrazseo.com/glossario/entidade/) (entrada del glosario de Lucas Ferraz SEO): qué es una entidad para Google y las IA y en qué se diferencia de una palabra clave.
- [Como uma entidade no Knowledge Graph se consolida](https://lucasferraz.com/blog/entidade-no-knowledge-graph/) (artículo en lucasferraz.com): cómo Google reconoce una entidad, con sameAs, fuentes que la confirman, Wikidata y la Knowledge Graph Search API.
- [Como conferir o item certo do Wikidata antes do sameAs](https://lucasferraz.com/blog/conferir-item-do-wikidata/) (artículo en lucasferraz.com): cómo encontrar y comprobar el QID de Wikidata antes de añadirlo a sameAs, con verificación en lote por la API.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI que valida un @graph JSON-LD: @id duplicado, referencias sueltas, nodos aislados.
- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): Plantillas de JSON-LD organizadas por tipo de sitio y de página, cada una con un @graph completo.
- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): Plantillas de JSON-LD para negocios y publishers brasileños.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI que compara las preguntas frecuentes visibles en el HTML con el FAQPage del JSON-LD.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que puntúa la preparación técnica de un sitio para la búsqueda con IA (llms.txt, bots de IA en robots.txt, schema de entidad).

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/entity-sameas-check/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
