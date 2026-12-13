%%%
Title = "MISP object template format"
abbrev = "MISP object template format"
category = "info"
docName = "draft-dulaunoy-misp-object-template-format"
ipr= "trust200902"
area = "Security"
submissiontype = "independent"

[seriesInfo]
name = "Internet-Draft"
value = "draft-06"
stream = "independent"
status = "informational"

[[author]]
initials="A."
surname="Dulaunoy"
fullname="Alexandre Dulaunoy"
abbrev="CIRCL"
organization = "Computer Incident Response Center Luxembourg"
 [author.address]
 email = "alexandre.dulaunoy@circl.lu"
 phone = "+352 247 88444"
  [author.address.postal]
  street = "122, rue Adolphe Fischer"
  city = "Luxembourg"
  code = "L-1521"
  country = "Luxembourg"
[[author]]
initials="A."
surname="Iklody"
fullname="Andras Iklody"
abbrev="CIRCL"
organization = "Computer Incident Response Center Luxembourg"
 [author.address]
 email = "andras.iklody@circl.lu"
 phone = "+352 247 88444"
  [author.address.postal]
  street = "122, rue Adolphe Fischer"
  city = "Luxembourg"
  code = "L-1521"
  country = "Luxembourg"
%%%

.# Abstract


This document specifies the JSON format for templates used to construct MISP objects. It also describes the relationship catalogue used by MISP object references. A public directory of templates and relationship definitions is available.

{mainmatter}

# Introduction

MISP [@?MISP-P] events can contain individual attributes as well as
objects. An object groups related attributes to describe a single
entity or observation, such as a file or a payment card.

Templates define the available attribute relations, their types, and
the requirements for creating objects of a given kind. Reusing the
same template lets producers and consumers interpret those objects
consistently.

The public template directory also provides a vocabulary for MISP
object references, including relationships from an object to another
object or to an attribute.

##  Conventions and Terminology

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**", "**SHALL NOT**",
"**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**", "**MAY**", and "**OPTIONAL**" in this
document are to be interpreted as described in RFC 2119 [@!RFC2119].

# Format

A MISP object template is a JSON object [@!RFC8259]. It contains the
metadata that identifies the template and an `attributes` object that
defines the available attribute relations. The examples below use the
template catalogue bundled with MISP 3.0 [@?MISP-3] [@?MISP-O-3].

## Template Metadata

### uuid

The `uuid` field **MUST** be present and **MUST** be a JSON string
containing the template's Universally Unique Identifier (UUID)
[@!RFC4122]. Publishers **MUST** preserve the UUID across revisions
and distribution of the same template. UUID version 4 is **RECOMMENDED**
for new templates.

### version

The `version` field **MUST** be present and **MUST** be a JSON integer.
Publishers **MUST** increase it when publishing a revised definition
under the same UUID. Together, `uuid` and `version` identify a specific
template revision. MISP objects carry these values in `template_uuid`
and `template_version`, respectively.

### name

The `name` field **MUST** be present and **MUST** be a JSON string naming
the template and the objects created from it.

### meta-category

The `meta-category` field **MUST** be present and **MUST** be a JSON
string grouping the template with related templates. The public
directory schema defines the categories accepted for contributions to
that directory.

### description

The `description` field **MUST** be present and **MUST** be a JSON string
describing the meaning of objects created from the template.

### required and requiredOneOf

The optional `required` and `requiredOneOf` fields are JSON arrays of
unique strings. Each string **MUST** name a member of the template's
`attributes` object. An object conforming to the template **MUST**
contain at least one attribute for each relation in `required` and
at least one attribute for any of the relations in a non-empty
`requiredOneOf` array. Both constraints apply when both arrays are
non-empty. An absent or empty array adds no constraint.

## attributes

The `attributes` field **MUST** be present and **MUST** be a JSON object.
Each member name identifies an attribute relation and its value is
the JSON object defining that relation. The member name becomes
`object_relation` on attributes created from that definition.
For example, the `cc-number` member defines the `cc-number` relation.

### misp-attribute

The `misp-attribute` field **MUST** be present and **MUST** be a JSON
string containing a case-sensitive MISP Attribute type. It supplies
the `type` of the resulting attribute.

### description

The `description` field **MUST** be present and **MUST** be a JSON
string describing the attribute in the context of its relation.

### ui-priority

The `ui-priority` field **MUST** be present and **MUST** be a JSON
number. Higher values indicate higher display priority in MISP 3.0.

### categories

The optional `categories` field is a JSON array of unique strings.
Each entry **MUST** name a MISP Attribute category. Template authors
**SHOULD** list only categories allowed for the `misp-attribute` type
by the intended MISP version. The directory schema checks category
names independently of the type. For example, the `domain-ip`
template bundled with MISP 3.0.0 [@?MISP-O-3] listed both
`Network activity` and `External analysis` for its `port` relation.
MISP 3.0 accepts the first choice and rejects the second. Version
12 of the template lists only `Network activity`.
Use the MISP instance's `attributes/describeTypes` endpoint to check
allowed category and type combinations. When the list is absent or
empty, MISP 3.0 derives category choices from the type.

### multiple

The optional `multiple` field is a JSON boolean. A value of `true`
allows more than one attribute with this relation in the same object.
A value of `false` or omission limits the relation to one attribute.

### disable_correlation

The optional `disable_correlation` field is a JSON boolean. A value of
`true` requests that correlation be disabled by default for attributes
created from the relation.

### to_ids

The optional `to_ids` field is a JSON boolean that specifies a default
for the resulting attribute's IDS flag in consumers that honor it.
The MISP 3.0 server's object-template importer does not store this flag
on template elements. Its object form initially uses the attribute
type's default. PyMISP can use the template's `to_ids` value when
creating attributes.

### recommended

The optional `recommended` field is a JSON boolean that indicates
whether the relation is recommended. It is advisory and does not
change `required` or `requiredOneOf`.

### sane_default and values_list

The optional `sane_default` and `values_list` fields are JSON arrays
of unique strings. `sane_default` supplies suggested values and
permits manual entry. `values_list` defines a fixed set of choices.
Both fields can occur on the same relation. The MISP 3.0 object form
uses a non-empty `values_list` in preference to `sane_default`.
These fields describe the template's value choices. The MISP 3.0
server's template conformity check enforces required relations and
multiplicity. Consumers validating fixed choices independently
**SHOULD** honor `values_list` when it is non-empty.

## Sample Object Templates

The following two definitions are from the catalogue bundled with
MISP 3.0 [@?MISP-O-3].

### credit-card object template

~~~~
{
  "attributes": {
    "bank_name": {
      "description": "Name of the bank which have issued the card",
      "misp-attribute": "text",
      "ui-priority": 0
    },
    "card-security-code": {
      "description": "Card security code (CSC, CVD, CVV, CVC and SPC) as embossed or printed on the card.",
      "misp-attribute": "text",
      "ui-priority": 0
    },
    "cc-number": {
      "description": "credit-card number as encoded on the card.",
      "misp-attribute": "cc-number",
      "ui-priority": 0
    },
    "comment": {
      "description": "A description of the card.",
      "misp-attribute": "comment",
      "ui-priority": 0
    },
    "expiration": {
      "description": "Maximum date of validity",
      "misp-attribute": "datetime",
      "ui-priority": 0
    },
    "iin": {
      "description": "International Issuer Number (First eight digits of the credit card number",
      "misp-attribute": "text",
      "ui-priority": 0
    },
    "issued": {
      "description": "Initial date of validity or issued date.",
      "misp-attribute": "datetime",
      "ui-priority": 0
    },
    "name": {
      "description": "Name of the card owner.",
      "misp-attribute": "text",
      "ui-priority": 0
    },
    "version": {
      "description": "Version of the card.",
      "misp-attribute": "text",
      "ui-priority": 0
    }
  },
  "description": "A payment card like credit card, debit card or any similar cards which can be used for financial transactions.",
  "meta-category": "financial",
  "name": "credit-card",
  "requiredOneOf": [
    "cc-number"
  ],
  "uuid": "2b9c57aa-daba-4330-a738-56f18743b0c7",
  "version": 3
}
~~~~

### credential object template

~~~~
{
  "attributes": {
    "format": {
      "description": "Format of the password(s)",
      "disable_correlation": true,
      "misp-attribute": "text",
      "ui-priority": 1,
      "values_list": [
        "clear-text",
        "hashed",
        "encrypted",
        "unknown"
      ]
    },
    "notification": {
      "description": "Mention of any notification(s) towards the potential owner(s) of the credential(s)",
      "disable_correlation": true,
      "misp-attribute": "text",
      "multiple": true,
      "ui-priority": 1,
      "values_list": [
        "victim-notified",
        "service-notified",
        "none"
      ]
    },
    "origin": {
      "description": "Origin of the credential(s)",
      "disable_correlation": true,
      "misp-attribute": "text",
      "sane_default": [
        "bruteforce-scanning",
        "malware-analysis",
        "memory-analysis",
        "network-analysis",
        "leak",
        "unknown"
      ],
      "ui-priority": 1
    },
    "password": {
      "description": "Password",
      "misp-attribute": "text",
      "multiple": true,
      "ui-priority": 1
    },
    "text": {
      "description": "A description of the credential(s)",
      "disable_correlation": true,
      "misp-attribute": "text",
      "ui-priority": 1
    },
    "type": {
      "description": "Type of password(s)",
      "disable_correlation": true,
      "misp-attribute": "text",
      "ui-priority": 1,
      "values_list": [
        "password",
        "api-key",
        "encryption-key",
        "unknown"
      ]
    },
    "use-at": {
      "description": "The link identifying where the credential is used.",
      "disable_correlation": true,
      "misp-attribute": "link",
      "multiple": true,
      "ui-priority": 0
    },
    "username": {
      "description": "Username related to the password(s)",
      "misp-attribute": "text",
      "ui-priority": 1
    }
  },
  "description": "Credential describes one or more credential(s) including password(s), api key(s) or decryption key(s).",
  "meta-category": "misc",
  "name": "credential",
  "requiredOneOf": [
    "password",
    "username"
  ],
  "uuid": "a27e98c9-9b0e-414c-8076-d201e039ca09",
  "version": 5
}
~~~~

# Object Relationships

The public relationship catalogue supplies a vocabulary for
`relationship_type` in MISP object references. Each reference has
a source object and a target. Read the relationship's description
from source to target.

The catalogue is a JSON object. It **MUST** contain `name`,
`description`, and `uuid` as JSON strings, `version` as a JSON
integer, and `values` as an array of relationship definitions.
Each entry in `values` has the following fields.

## name

The `name` field **MUST** be present and **MUST** be a non-empty
JSON string unique within the catalogue. It is the identifier
used in an object reference. Preserve its exact spelling when
reading an existing reference.

## description

The `description` field **MUST** be present and **MUST** be a
non-empty JSON string describing the source-to-target relationship.

## format

The `format` field **MUST** be present and **MUST** be a non-empty
JSON array of unique, non-empty strings. Its tags identify
associated formats or vocabularies, such as `misp` or `stix-2.0`.
A tag alone does not define an exporter mapping. MISP 3.0 imports
entries regardless of whether their tags include `misp`.

## opposite

The optional `opposite` field is a non-empty JSON string naming
the relationship to use with the source and target reversed.
When present, it **MUST** name an entry in the same catalogue
whose `opposite` points back to the original entry. For example,
`authored-by` connects a document to a person, and `is-author-of`
connects that person to the document. An omitted `opposite`
specifies no inverse. This field is catalogue metadata and does
not create a reverse object reference in MISP 3.0.

# Directory

The public MISP object template directory [@?MISP-O] stores each
template in `objects/<name>/definition.json`. Its
[template index](https://github.com/MISP/misp-objects/tree/main/objects)
and [browsable documentation](https://www.misp-project.org/objects.html)
list the available templates. The
[object template schema](https://github.com/MISP/misp-objects/blob/main/schema_objects.json)
defines the directory's accepted fields and values.

The default relationship catalogue is
[relationships/definition.json](https://github.com/MISP/misp-objects/blob/main/relationships/definition.json).
The [relationship schema](https://github.com/MISP/misp-objects/blob/main/schema_relationships.json)
defines its JSON structure. The
[relationship usage guidance](https://github.com/MISP/misp-objects/blob/main/relationships/README.md)
documents directions, legacy names, and catalogue validation.

The live directory evolves independently of the MISP release
schedule. For the templates and relationship vocabulary shipped
with MISP 3.0.0, use the catalogue revision pinned by that release
[@?MISP-3] [@?MISP-O-3].

## Scope of the Template Directory

The MISP 3.0.0 catalogue [@?MISP-O-3] contains 504 templates across
15 meta-categories. The table gives the number of templates in each
meta-category and a selection of their names.

| Meta-category | Count | Example templates |
|---------------|------:|-------------------|
| misc | 276 | `credential`, `incident`, `yara` |
| network | 90 | `domain-ip`, `email`, `x509` |
| followthemoney | 51 | `ftm-Company`, `ftm-Ownership` |
| file | 44 | `file`, `elf`, `pe`, `ai-sbom` |
| financial | 9 | `bank-account`, `credit-card` |
| vulnerability | 9 | `vulnerability`, `epss-score` |
| climate | 6 | `scrippsco2-co2-daily` |
| threat-hunting | 4 | `threat-hunt-query` |
| health | 3 | `covid19-csse-daily-report` |
| detection | 2 | `prompt-injection-observation` |
| internal | 2 | `diamond`, `target-system` |
| iot | 2 | `iot-device`, `iot-firmware` |
| marine | 2 | `ais`, `ais-observation` |
| mobile | 2 | `phone-number` |
| transport | 2 | `drone-rid-observation` |

# Acknowledgements

The authors wish to thank all the MISP community who are supporting the creation
of open standards in threat intelligence sharing.

<reference anchor='MISP-P' target='https://github.com/MISP'>
  <front>
   <title>MISP Project - Malware Information Sharing Platform and Threat Sharing</title>
   <author initials='' surname='MISP' fullname='MISP Community'></author>
   <date></date>
  </front>
</reference>

<reference anchor='MISP-O' target='https://github.com/MISP/misp-objects'>
  <front>
   <title>MISP Objects - shared and common object templates</title>
   <author initials='' surname='MISP' fullname='MISP Community'></author>
   <date></date>
  </front>
</reference>

<reference anchor='MISP-3' target='https://github.com/MISP/MISP/releases/tag/v3.0.0'>
  <front>
   <title>MISP 3.0.0 release</title>
   <author initials='' surname='MISP' fullname='MISP Community'></author>
   <date></date>
  </front>
</reference>

<reference anchor='MISP-O-3' target='https://github.com/MISP/misp-objects/tree/478075d8a79fa9e0b01f79a1835a64f2461fa866'>
  <front>
   <title>MISP Objects catalogue bundled with MISP 3.0.0</title>
   <author initials='' surname='MISP' fullname='MISP Community'></author>
   <date></date>
  </front>
</reference>

{backmatter}
