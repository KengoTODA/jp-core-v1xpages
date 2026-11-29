# JP Core Composition ClinicalNote Common Profile - HL7 FHIR JP Core ImplementationGuide v1.3.0-dev

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **JP Core Composition ClinicalNote Common Profile**

## Resource Profile: JP Core Composition ClinicalNote Common Profile 

* **項目**: *定義URL*
  * **内容**: http://jpfhir.jp/fhir/core/StructureDefinition/JP_Composition_ClinicalNote_Common
* **項目**: *Version*
  * **内容**: 1.3.0-dev
* **項目**: *Name*
  * **内容**: JP_Composition_ClinicalNote_Common
* **項目**: *Title*
  * **内容**: JP Core Composition ClinicalNote Common Profile
* **項目**: *Status*
  * **内容**: Active ( 2026-11-28 )
* **項目**: *Copyright*
  * **内容**: Copyright Japan FHIR Implementation Infrastructure Study Group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会FHIR国内実装基盤研究会

 
このプロファイルは、Compositionリソースに対して、診療記録等に関する情報を送受信するための共通の制約と拡張を定めたものである。 

## スコープ

JP_Composition_ClinicalNote_Commonプロファイル（以下、「本プロファイル」）は、Compositionリソースで記述できる、医療従事者が作成した患者に関する記録全般を対象とする。

## 想定シナリオ

本プロファイルは、共通プロファイルであるため特定のシナリオを想定しない。

## プロファイル定義

**Usages:**

* Derived from this Profile: [JP Core Composition ClinicalNote SOAP Profile](StructureDefinition-jp-composition-clinicalnote-soap.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/jpfhir.jp.core|current/StructureDefinition/jp-composition-clinicalnote-common)

### プロファイル詳細

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-jp-composition-clinicalnote-common.csv), [Excel](StructureDefinition-jp-composition-clinicalnote-common.xlsx), [Schematron](StructureDefinition-jp-composition-clinicalnote-common.sch) 

### 必須要素

本プロファイルに準拠するためには、次の項目の値が存在しなければならない。

* status : 記録のステータス
* type : 記録の種別
* subject : 記録が書かれた対象の患者
* date : 記録の最終更新日時
* author : 記録の作成者
* title : 記録の人間向けのタイトル

### Extensions定義

本プロファイルで定義された拡張は次の通りである。

| | | | |
| :--- | :--- | :--- | :--- |
| 記事グループNo | 記事グループの連番《section配下》 | [JP_Composition_GroupNo](StructureDefinition-jp-composition-groupno.md) | integer |
| イベント日時 | 記録/記事が書かれた対象の日時《リソース直下ないしsection.section配下》 | [JP_Composition_EventDateTime](StructureDefinition-jp-composition-eventdatetime.md) | dateTime |
| 記事入力日時 | 記事ごとの入力日時《section配下》 | [JP_Composition_DataEnterDateTime](StructureDefinition-jp-composition-dataenterdatetime.md) | dateTime |
| サムネイル画像 | 添付ファイルや添付画像などのサムネイル画像《section配下》 | [JP_Composition_ThumbnailImage](StructureDefinition-jp-composition-thumnailimage.md) | Attachment |

また、外部で定義された以下の拡張を使用する。

| | | | |
| :--- | :--- | :--- | :--- |
| 診療科 | 記事が書かれた診療科《リソース直下》 | [JP_Common_Department](StructureDefinition-jp-common-department.md) | CodeableConcept |
| 版数 | 記事のバージョン《リソース直下》 | [composition-clinicaldocument-versionNumber] | string |

### 制約一覧

本プロファイルで追加された制約は以下の通りである。

* subject : 本プロファイルでは必須とする

### 項目の追加

本プロファイルで追加された項目は以下の通りである。

* 版数（拡張「[composition-clinicaldocument-versionNumber]」を使用）：記録の版数
* 診療科（拡張「[JP_Common_Department](StructureDefinition-jp-common-department.md)」を使用）：記録が書かれた診療科
* 記録種別（type要素、category要素を使用）：記録の種別
* イベント日時（拡張「[JP_Composition_EventDateTime](StructureDefinition-jp-composition-eventdatetime.md)」を使用）：記録/記事が書かれた対象の日時。対象日時は通常date要素と同じになるが、事後入力によりdate要素と異なる場合に使用する。
* 対象患者（subject要素を使用）：記録の対象となった患者
* 最終更新日時（date要素を使用）：記録全体を更新した最終日時
* 入力者（author要素を使用）：記録全体を入力した医療従事者
* タイトル（title要素を使用）：記録全体のタイトル
* 記事グループNo（拡張「[JP_Composition_GroupNo](StructureDefinition-jp-composition-groupno.md)」を使用）：記事グループをまとめる連番
* 記事入力日時（拡張「[JP_Composition_DataEnterDateTime](StructureDefinition-jp-composition-dataenterdatetime.md)」を使用）：記事を入力した日時。記事の入力日時は通常date要素と同じになるが、確定後の追記によりdate要素と異なる場合に使用する。
* 記事入力者（section.authorを使用）：記事を入力した医療従事者
* 記事テキスト（section.textを使用）：記事のテキスト
* サムネイル画像（拡張「[JP_Composition_ThumbnailImage](StructureDefinition-jp-composition-thumnailimage.md)」を使用）：添付ファイルや添付画像のサムネイル画像

## 利用方法

### OperationおよびSearch Parameter 一覧

#### Search Parameter一覧

| | | | |
| :--- | :--- | :--- | :--- |
| SHALL | identifier | token | GET [base]/Compoisition?identifier=http://myhospital.com/fhir/Compoisition|123 |
| SHOULD | patient | reference | GET [base]/Compoisition?patient=Patient/123 |
| MAY | patient,type | reference,token | GET [base]/Compoisition?patient=Patient/123&type=11506-3 |
| MAY | patient,date | reference,date | GET [base]/Compoisition?patient=Patient/123&date=ge2026-08-24 |
| MAY | patient,type,date | reference,token,date | GET [base]/Compoisition?patient=Patient/123&type=11506-3&date=ge2026-08-24 |

##### 必須検索パラメータ

本プロファイルに準拠するためには、以下の検索パラメータをサポートしなければならない（SHALL）

1. 検索パラメータidentifierを指定し、レコードIDなどの識別子によりCompoisitionを検索

```
GET [base]/Compoisition?identifier={system|}[code]

```

例：

```
GET [base]/Compoisition?identifier=http://myhospital.com/fhir/Compoisition|123

```

指定された識別子に一致するCompoisitionリソースを含むBundleを検索する。

##### 推奨検索パラメータ

本プロファイルに準拠するためには、以下の検索パラメータをサポートすることが推奨される（SHOULD）

1. 検索パラメータpatientを指定し、該当するすべてのCompoisitionを検索

```
GET [base]/Compoisition?patient={reference}

```

例：

```
GET [base]/Compoisition?patient=Patient/123

```

指定された患者のすべてのCompoisitionリソースを含むBundleを検索する。

##### 追加検索パラメータ

オプションとして次の検索パラメータをサポートすることができる（MAY）

1. 検索パラメータpatientとtypeを指定し、該当するすべてのCompoisitionを検索

```
   GET [base]/Compoisition?patient={reference}&type={type}

```

例：

```
   GET [base]/Compoisition?patient=Patient/123&type=11506-3

```

指定された患者および記録種別のすべてのCompoisitionを含むBundleを検索する。
1. 検索パラメータpatientとdateを指定し、該当するすべてのCompoisitionを検索
* dateに対する次の比較演算子のサポートを含む: gt,lt,ge,le
* AND検索のオプションのサポートを含む (例えば.date=[date]&date=[date]&…)

```
   GET [base]/Compoisition?patient={reference}&date={gt|lt|ge|le}[date]{&date={gt|lt|ge|le}[date]&...}

```

例：

```
   GET [base]/Compoisition?patient=Patient/123&date=ge2026-08-24

```

指定された患者および入力日のすべてのCompoisitionを含むBundleを検索する。
1. 検索パラメータpatient, type, dateを指定し、該当するすべてのCompoisitionを検索
* dateに対する次の比較演算子のサポートを含む: gt,lt,ge,le
* AND検索のオプションのサポートを含む (例えば.date=[date]&date=[date]&…)

```
   GET [base]/Compoisition?patient={reference}&type={type}&date={gt|lt|ge|le}[date]{&date={gt|lt|ge|le}[date]&...}

```

例：

```
   GET [base]/Compoisition?patient=Patient/123&type=11506-3&date=ge2026-08-24

```

```
   GET [base]/Compoisition?patient=Patient/123&type=11506-3&date=ge2026-08-24

```

指定された患者、記録種別、入力日のすべてのCompoisitionを含むBundleを検索する。

##### オプション検索パラメータ

本プロファイルで追加定義されたオプション検索パラメータはない。

## 注意事項

### 記事テキストの記述方法について

C-CDA on FHIRのProgress Noteでは、同一種別のセクションのインスタンスは最大１個に制限されている一方、日本の電子カルテシステムの実装では複数の記事が記載できる場合がある。そこで、本プロファイルでは、同一種別のセクションのインスタンスを複数許すことにより複数の記事を記述できるようにする。その場合、記事の順序は配列の並びで表すこととする。また、記事はすべてトップレベルのセクションに記述し、サブセクションは使用しない。

記事テキストはセクションのtext.div要素でXHTML形式で記述する。

### 記録の版数の記述方法について

記録の版数を記述するには、FHIRで定義されている「[composition-clinicaldocument-versionNumber]」拡張を使用して、string型で記述する。url要素の値は「http://hl7.org/fhir/StructureDefinition/composition-clinicaldocument-versionNumber」とする。版数の形式は実装依存とし、本プロファイルでは規定しない。

版数「2」の場合のインスタンス例を示す。

```
  "extension": [ {
    "url": "http://hl7.org/fhir/StructureDefinition/composition-clinicaldocument-versionNumber",
    "valueString": "2"
  } ]

```

### 診療科の記述方法について

記録を記載した診療科は、Compositionリソースの標準的な要素では記述が難しいため、JP Coreで定義されている「[JP_Common_Department](StructureDefinition-jp-common-department.md)」拡張を使用してCodeabacleConcept型で記述する。使用する標準コードはSS-MIX2診療科コードを推奨する。

診療科が「内科」の場合のインスタンス例を示す。

```
  "extension": [ {
    "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Common_Department",
    "valueCodeableConcept": {
      "coding": [ {
        "system": "http://jami.jp/SS-MIX2/CodeSystem/ClinicalDepartment",
        "code": "01",
        "display": "内科"
      } ]
    }
  } ]

```

### イベント日時の記述方法について

イベント日時は、記録/記事が書かれた対象の日時のことで、通常date要素と同じ値になるはずであるが、いわゆる事後入力や確定後の追記によりdate要素と異なる値になる場合には、拡張「[JP_Composition_EventDateTime](StructureDefinition-jp-composition-eventdatetime.md)」を使用してdateTime型で記述する。 Compositionリソース直下のイベント日時は、記録全体が書かれた対象の日時（別名「診察日時」）を記述する。セクション配下のイベント日時は、そのセクションの記事が書かれた対象の日時を記述する。

イベント日時が「2026-08-19 11:00:00」の場合のインスタンス例を示す。

```
  "extension": [ {
    "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_EventDateTime",
    "valueDateTime": "2026-08-19T11:00:00+09:00"
  } ]

```

### 最終更新日時の記述方法について

記録全体の最終更新日時は、date要素を使用してdateTime型で記述する。

入力日時が「2026-08-19 11:00:02」の場合のインスタンス例を示す。

```
  "date": "2026-08-19T11:00:02+09:00"

```

### 入力者の記述方法について

記録全体の入力者は、author要素を使用して、Reference型で入力者を記述したPractitioner等のリソースを参照する。

入力者が「Practitioner/1234567」の場合のインスタンス例を示す。

```
  "author": [ {
    "reference": "Practitioner/1234567"
  } ]

```

### タイトルの記述方法について

タイトルは、必須要素であるtitle要素を使用して、string型で記述する。本プロファイルでは、「経過記録」など記録種別の名称を記載することを推奨するが、記録ごとのタイトルがあればそれを記載してもよい。

タイトルが「経過記録」の場合のインスタンス例を示す。

```
  "title": "経過記録"

```

### 記事入力日時の記述方法について

記事ごとの入力日時は通常date要素と同じ値になるが、確定後の追記によりdate要素と異なる値となる場合がある。その場合、セクションの「[JP_Composition_DataEnterDateTime](StructureDefinition-jp-composition-dataenterdatetime.md)」拡張を使用して、dateTime型で記述する。

下記はO欄の一部の記事のみ入力日時が異なる場合のインスタンス例を示す。

```
  "date": "2024-08-19T11:00:02+09:00",
  "author": [ {
    "reference": "Practitioner/1234567"
  } ],
  "section": [ {
    "title": "Objective Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "61149-1",
        "display": "Objective Section"
      } ]
    },
    "entry": [ {
      "reference": "DocumentReference/00000040.20240819.110720.Z999.1.20.000.-3.O00.0"
    } ]
  }, {
    "extension": [ {
      "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_DataEnterDateTime",
      "valueDateTime": "2024-08-19T11:07:20+09:00"
    } ],
    "title": "Objective Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "61149-1",
        "display": "Objective Section"
      } ]
    },
    "author": [ {
      "reference": "Practitioner/1000231"
    } ],
    "text": {
      "status": "additional",
      "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>下肺野の過膨張や肺炎の影が見られ、ウイルス性の肺炎と思われる。</p><p/></div>"
    }
  }, {
    "extension": [ {
      "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_DataEnterDateTime",
      "valueDateTime": "2024-08-19T11:00:02+09:00"
    } ],
    "title": "Objective Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "61149-1",
        "display": "Objective Section"
      } ]
    },
    "author": [ {
      "reference": "Practitioner/1000231"
    } ],
    "text": {
      "status": "additional",
      "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>【検体検査結果】</p><p>生化学Ａ,糖・有機酸,尿定量（新尿）,尿一般,血液一般 採取日時：2024-08-19 </p><p>総蛋白                         4.7</p><p>TP(その他)                     0.5</p><p><b>ALB                     H 41</b></p><p>C3                             </p><p/></div>"
    }
  } ]

```

### 記事入力者の記述方法について

記事ごとの入力者は通常記録全体の入力者であるauthor要素の値と同じになるが、確定後の追記で異なる医療従事者が入力した場合は異なる値になる。そのような場合、セクションのauthor要素を使用して記事ごとの入力者を記述する。

インスタンス例については、前節の記事入力日時を参照のこと。

### 添付ファイル、添付画像とそのサムネイル画像の記述方法について

記事に張り付けた添付ファイルや添付画像は、DocumentReferenceリソースを使用して記述し、entry要素から参照することとする。DocumentReferenceでの記述方法は本プロファイルでは規定しない。

また、添付ファイルや添付画像のサムネイル画像を記述するには、セクションの「[JP_Composition_ThumbnailImage](StructureDefinition-jp-composition-thumnailimage.md)」拡張を使用して、Attachment型で記述する。画像データはdata要素にBase64でエンコードしたテキストとしてセットし、そのMIMEタイプをcontentType要素にセットする。この拡張は複数指定可能であり、複数のサムネイル画像を持たせることができる。

なお、text.div要素の中に記事テキストの一部として埋め込まれる画像（ここでは「埋め込み画像」と呼ぶ）については、DocumentReferenceリソースを使用して記述する必要はない。埋め込み画像の場合も、「[JP_Composition_ThumbnailImage](StructureDefinition-jp-composition-thumnailimage.md)」拡張でサムネイル画像を記述することはできる。

添付画像本体とサムネイル画像のインスタンス例を示す。（サムネイル画像の画像データは先頭部分のみ）

```
  "section": [ {
    "extension": [ {
      "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_ThumnailImage",
      "valueAttachment": {
        "contentType": "image/jpeg",
        "data": "/9j/4AAQSkZJRgABAQAAAQABAAD/..."
      }
    } ],
    "title": "Objective Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "61149-1",
        "display": "Objective Section"
      } ]
    },
    "entry": [ {
      "reference": "DocumentReference/00000040.20240819.110720.Z999.1.20.000.-3.O00.0"
    } ]
  } ]

```

本実装ガイドへのご質問・ご指摘については、
[GitHub Issue](https://github.com/jami-fhir-jp-wg/jp-core-v1x/issues)および
[GitHub PullRequest](https://github.com/jami-fhir-jp-wg/jp-core-v1x/pulls)にて受け付けている。

## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "jp-composition-clinicalnote-common",
  "url" : "http://jpfhir.jp/fhir/core/StructureDefinition/JP_Composition_ClinicalNote_Common",
  "version" : "1.3.0-dev",
  "name" : "JP_Composition_ClinicalNote_Common",
  "title" : "JP Core Composition ClinicalNote Common Profile",
  "status" : "active",
  "date" : "2026-11-28",
  "publisher" : "FHIR Japanese implementation research working group in Japan Association of Medical Informatics (JAMI)",
  "contact" : [
    {
      "name" : "FHIR Japanese implementation research working group in Japan Association of Medical Informatics (JAMI)",
      "telecom" : [
        {
          "system" : "url",
          "value" : "http://jpfhir.jp"
        },
        {
          "system" : "email",
          "value" : "office@hlfhir.jp"
        }
      ]
    }
  ],
  "description" : "このプロファイルは、Compositionリソースに対して、診療記録等に関する情報を送受信するための共通の制約と拡張を定めたものである。",
  "jurisdiction" : [
    {
      "coding" : [
        {
          "system" : "urn:iso:std:iso:3166",
          "code" : "JP",
          "display" : "Japan"
        }
      ]
    }
  ],
  "copyright" : "Copyright Japan FHIR Implementation Infrastructure Study Group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会FHIR国内実装基盤研究会",
  "fhirVersion" : "4.0.1",
  "mapping" : [
    {
      "identity" : "workflow",
      "uri" : "http://hl7.org/fhir/workflow",
      "name" : "Workflow Pattern"
    },
    {
      "identity" : "rim",
      "uri" : "http://hl7.org/v3",
      "name" : "RIM Mapping"
    },
    {
      "identity" : "cda",
      "uri" : "http://hl7.org/v3/cda",
      "name" : "CDA (R2)"
    },
    {
      "identity" : "fhirdocumentreference",
      "uri" : "http://hl7.org/fhir/documentreference",
      "name" : "FHIR DocumentReference"
    },
    {
      "identity" : "w5",
      "uri" : "http://hl7.org/fhir/fivews",
      "name" : "FiveWs Pattern Mapping"
    }
  ],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Composition",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Composition",
  "derivation" : "constraint",
  "differential" : {
    "element" : [
      {
        "id" : "Composition",
        "path" : "Composition",
        "short" : "診療記録に関する詳細な情報",
        "definition" : "診療記録に関する詳細な情報",
        "constraint" : [
          {
            "key" : "consistent-article-group-extension",
            "severity" : "error",
            "human" : "記事グループ番号は対象セクションすべてに指定するか、すべて省略する",
            "expression" : "section.extension('http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_GroupNo').empty()\nor\nsection.all(extension('http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_GroupNo').exists())",
            "source" : "http://jpfhir.jp/fhir/core/StructureDefinition/JP_Composition_ClinicalNote_Common"
          }
        ]
      },
      {
        "id" : "Composition.extension",
        "path" : "Composition.extension",
        "slicing" : {
          "discriminator" : [
            {
              "type" : "value",
              "path" : "url"
            }
          ],
          "rules" : "open"
        }
      },
      {
        "id" : "Composition.extension:versionNumber",
        "path" : "Composition.extension",
        "sliceName" : "versionNumber",
        "short" : "記録の版数",
        "definition" : "記録の版数。形式は実装依存とし、本プロファイルでは規定しない。",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://hl7.org/fhir/StructureDefinition/composition-clinicaldocument-versionNumber|5.4.1"
            ]
          }
        ]
      },
      {
        "id" : "Composition.extension:department",
        "path" : "Composition.extension",
        "sliceName" : "department",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Common_Department"
            ]
          }
        ]
      },
      {
        "id" : "Composition.extension:eventDateTime",
        "path" : "Composition.extension",
        "sliceName" : "eventDateTime",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_EventDateTime"
            ]
          }
        ]
      },
      {
        "id" : "Composition.subject",
        "path" : "Composition.subject",
        "short" : "記録の対象患者",
        "definition" : "記録の対象となった患者",
        "min" : 1,
        "type" : [
          {
            "code" : "Reference",
            "targetProfile" : ["http://jpfhir.jp/fhir/core/StructureDefinition/JP_Patient"]
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Composition.date",
        "path" : "Composition.date",
        "short" : "記録の最終更新日時",
        "definition" : "記録の最終更新日時",
        "mustSupport" : true
      },
      {
        "id" : "Composition.author",
        "path" : "Composition.author",
        "short" : "記録の作成者",
        "definition" : "記録を作成した人物",
        "mustSupport" : true
      },
      {
        "id" : "Composition.title",
        "path" : "Composition.title",
        "short" : "記録の人間向けのタイトル",
        "definition" : "記録の人間向けのタイトル"
      },
      {
        "id" : "Composition.attester",
        "path" : "Composition.attester",
        "short" : "記録の承認者",
        "definition" : "記録を承認した人物。作成責任者",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section",
        "path" : "Composition.section",
        "short" : "セクション",
        "definition" : "セクション"
      },
      {
        "id" : "Composition.section.extension",
        "path" : "Composition.section.extension",
        "slicing" : {
          "discriminator" : [
            {
              "type" : "value",
              "path" : "url"
            }
          ],
          "rules" : "open"
        }
      },
      {
        "id" : "Composition.section.extension:groupNo",
        "path" : "Composition.section.extension",
        "sliceName" : "groupNo",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_GroupNo"
            ]
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Composition.section.extension:eventDateTime",
        "path" : "Composition.section.extension",
        "sliceName" : "eventDateTime",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_EventDateTime"
            ]
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Composition.section.extension:dataEnterDateTime",
        "path" : "Composition.section.extension",
        "sliceName" : "dataEnterDateTime",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_DataEnterDateTime"
            ]
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Composition.section.extension:thumbnailImage",
        "path" : "Composition.section.extension",
        "sliceName" : "thumbnailImage",
        "min" : 0,
        "max" : "*",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_ThumbnailImage"
            ]
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Composition.section.title",
        "path" : "Composition.section.title",
        "min" : 1,
        "mustSupport" : true
      },
      {
        "id" : "Composition.section.code",
        "path" : "Composition.section.code",
        "min" : 1,
        "mustSupport" : true
      },
      {
        "id" : "Composition.section.code.coding",
        "path" : "Composition.section.code.coding",
        "min" : 1
      },
      {
        "id" : "Composition.section.code.coding.system",
        "path" : "Composition.section.code.coding.system",
        "min" : 1
      },
      {
        "id" : "Composition.section.code.coding.code",
        "path" : "Composition.section.code.coding.code",
        "min" : 1
      },
      {
        "id" : "Composition.section.section",
        "path" : "Composition.section.section",
        "max" : "0"
      }
    ]
  }
}

```
