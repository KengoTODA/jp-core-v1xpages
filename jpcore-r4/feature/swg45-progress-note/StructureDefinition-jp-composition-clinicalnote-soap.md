# JP Core Composition ClinicalNote SOAP Profile - HL7 FHIR JP Core ImplementationGuide v1.3.0-dev

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **JP Core Composition ClinicalNote SOAP Profile**

## Resource Profile: JP Core Composition ClinicalNote SOAP Profile 

* **項目**: *定義URL*
  * **内容**: http://jpfhir.jp/fhir/core/StructureDefinition/JP_Composition_ClinicalNote_SOAP
* **項目**: *Version*
  * **内容**: 1.3.0-dev
* **項目**: *Name*
  * **内容**: JP_Composition_ClinicalNote_SOAP
* **項目**: *Title*
  * **内容**: JP Core Composition ClinicalNote SOAP Profile
* **項目**: *Status*
  * **内容**: Active ( 2026-11-01 )
* **項目**: *Copyright*
  * **内容**: Copyright Japan FHIR Implementation Infrastructure Study Group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会FHIR国内実装基盤研究会

 
このプロファイルは、Compositionリソースに対して、SOAP形式の経過記録等に関する情報を送受信するための制約と拡張を定めたものである。 

## スコープ

JP_Composition_ClinicalNote_SOAP プロファイル（以下、「本プロファイル」）のスコープは以下のとおりとする。

* SOAP形式で記述された記録全般を対象とする。電子カルテで医師が入力した経過記録が中心になるが、SOAP形式であれば経過記録であるかどうかや記載者が医師であるかどうかは問わない。
* DAR形式の看護記録や構造を持たない一般的な記録については、別にプロファイルを定義することとし、本プロファイルの対象としない。

## 想定シナリオ

本プロファイルは、以下のようなユースケースを想定する。

* SOAP形式の経過記録を電子カルテFHIR変換アダプタで出力して、外部システムで利用する
* 地域連携システムにおいてSOAP形式の経過記録を電子的に情報交換する
* 電子カルテに蓄積されたSOAP形式の経過記録を生成AIのインプットとして利用する

## プロファイル定義

**Usages:**

* Examples for this Profile: [Composition/jp-composition-progressnote-example-1](Composition-jp-composition-progressnote-example-1.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/jpfhir.jp.core|current/StructureDefinition/jp-composition-clinicalnote-soap)

### プロファイル詳細

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-jp-composition-clinicalnote-soap.csv), [Excel](StructureDefinition-jp-composition-clinicalnote-soap.xlsx), [Schematron](StructureDefinition-jp-composition-clinicalnote-soap.sch) 

### 必須要素

本プロファイルに準拠するためには、次の項目の値が存在しなければならない。

* status : 記録のステータス
* type : 記録の種別
* subject : 記録が書かれた対象の患者
* date : 記録の最終更新日時
* author : 記録の作成者
* title : 記録の人間向けのタイトル

### Extensions定義

本プロファイルで定義された拡張は特にない。なお、本プロファイルでは外部で定義された以下の拡張を使用する。

| | | | |
| :--- | :--- | :--- | :--- |
| 記事グループNo | 記事グループの連番《section配下》 | [JP_Composition_GroupNo](StructureDefinition-jp-composition-groupno.md) | integer |
| イベント日時 | 記録/記事が書かれた対象の日時《リソース直下ないしsection配下》 | [JP_Composition_EventDateTime](StructureDefinition-jp-composition-eventdatetime.md) | dateTime |
| 記事入力日時 | 記事ごとの入力日時《section配下》 | [JP_Composition_DataEnterDateTime](StructureDefinition-jp-composition-dataenterdatetime.md) | dateTime |
| サムネイル画像 | 添付ファイルや添付画像などのサムネイル画像《section配下》 | [JP_Composition_ThumbnailImage](StructureDefinition-jp-composition-thumnailimage.md) | Attachment |
| 診療科 | 記事が書かれた診療科《リソース直下》 | [JP_Common_Department](StructureDefinition-jp-common-department.md) | CodeableConcept |
| 版数 | 記事のバージョン《リソース直下》 | [composition-clinicaldocument-versionNumber] | string |

### 使用するセクション

本プロファイルで参考にした [C-CDA on FHIR Progress Note](https://hl7.org/fhir/us/ccda/StructureDefinition-Progress-Note.html) では多様なセクションが定義されているが、本プロファイルでは、そのうち以下のセクションを使用する。いずれもLOINCコードである。同一種別の記事テキストを複数記述するために、同一コードのセクションを複数使用することが可能である。

| | | |
| :--- | :--- | :--- |
| 11450-4 | Problems Section | 対象プロブレム |
| 61150-9 | Subjective Section | S欄 |
| 61149-1 | Objective Section | O欄 |
| 51848-0 | Assessment Section | A欄 |
| 18776-5 | Plan of Treatment Section | P欄 |
| 77599-9 | Additional documentation | その他（フリー欄） |

### 制約一覧

本プロファイルで追加された制約は以下の通りである。

* type : ValueSet「[JP_Composition_ClinicalNote_SOAP_Type_VS]」 の使用を推奨する。経過記録の場合、LOINCコード「11506-3」(Progress note)となる。
* section : 上記「使用するセクション」で定義されたセクションに限定する

また、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の以下の制約を引き継ぐ。

* subject : 本プロファイルでは必須とする

### 項目の追加

本プロファイルで追加された項目は特にない。

また、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」で追加された以下の項目を使用する。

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

本プロファイルで追加されたOperationおよびSearch Parameterは特にない。

#### サンプル

* [**経過記録**](Composition-jp-composition-progressnote-example-1.md)

## 注意事項

### Compositionリソースの全体構造

本プロファイルにおけるCompositionリソースの全体構造を下図に示す。

![](composition_progressnote_structure.svg)

### 記録の種別について

記録の種別はtype要素を使用してCodeableConcept型で記述する。使用するコードは、ValueSet「[JP_Composition_Type_ClinicalNote_SOAP_VS](ValueSet-jp-composition-type-clinicalnote-soap-vs.md)」を推奨するが、このValueSetにない場合には、それ以外のLOINCコードやローカルコードを使用してもよい。

category要素には、type要素と同じ値を指定することを推奨するが、多重度が「0..*」であるため、検索時に有用と思われるそれ以外の分類コードを追加指定してもよい。

### 対象プロブレムの記述方法について

記録の対象となったプロブレムがある場合、 「Problems Section」セクション（LOINCコード「11450-4」）で記述する。複数プロブレムを記載することが可能で、entry要素から対象プロブレムのConditionリソースを参照し、entry.display要素でプロブレム名を記載する。

対象プロブレムがフリー入力された場合など、Conditionリソースとして記述できない場合は、entry要素からのConditionリソースの参照は省略することができる。

「D#0 全体に関係 (医師)」と「D#1 ＲＳウイルス肺炎」の２つのプロブレムを対象とした場合のインスタンス例を示す。

```
 "section": [ {
    "title": "Problems Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "11450-4",
        "display": "Problems Section"
      } ]
    },
    "entry": [ {
      "reference": "Condition/00000040.-3.0",
      "display": "D#0　全体に関係 (医師)"
    }, {
      "reference": "Condition/00000040.3.0",
      "display": "D#1　ＲＳウイルス肺炎"
    } ]
  } ]

```

### 記事テキストの記述方法について

本プロファイルでは、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通り、記事テキストをトップレベルのセクションのtext.div要素でXHTML形式で記述し、サブセクションは使用しない。同一種別の記事テキストが複数記述したい場合は、同一コードのセクションを複数繰り返すことができる。

O欄に複数の記事を記載した場合のインスタンス例を示す。

```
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
    "title": "Objective Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "61149-1",
        "display": "Objective Section"
      } ]
    },
    "text": {
      "status": "additional",
      "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>下肺野の過膨張や肺炎の影が見られ、ウイルス性の肺炎と思われる。</p><p/></div>"
    }
  }, {
    "title": "Objective Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "61149-1",
        "display": "Objective Section"
      } ]
    },
    "text": {
      "status": "additional",
      "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>【検体検査結果】</p><p>生化学Ａ,糖・有機酸,尿定量（新尿）,尿一般,血液一般 採取日時：2024-08-19 </p><p>総蛋白                         4.7</p><p>TP(その他)                     0.5</p><p><b>ALB                     H 41</b></p><p>C3                             </p><p/></div>"
    }
  } ]

```

### 記録の版数の記述方法について

記録の版数を記述方法については、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通りとする。

### 診療科の記述方法について

記録を記載した診療科の記述方法については、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通りとする。

### イベント日時の記述方法について

イベント日時の記述方法については、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通りとする。

### 最終更新日時の記述方法について

最終更新日時の記述方法については、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通りとする。

### 入力者の記述方法について

入力者の記述方法については、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通りとする。

### タイトルの記述方法について

タイトルの記述方法については、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通りとする。

### 記事入力日時の記述方法について

記事ごとの入力日時の記述方法については、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通りとする。

### 記事入力者の記述方法について

記事ごとの入力者の記述方法については、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通りとする。

### 添付ファイル、添付画像とそのサムネイル画像の記述方法について

添付ファイル、添付画像とそのサムネイル画像の記述方法については、親プロファイル「[JP_Composition_ClinicalNote_Common](StructureDefinition-jp-composition-clinicalnote-common.md)」の記述の通りとする。

### 複数の記事グループの記述方法について

本プロファイルでは、１つの記録の中に対象プロブレムおよびSOAP形式の記事のセット（以下、「記事グループ」と呼ぶ）が複数存在する場合に対応する。そのような場合には、記事グループごとに１から始まる連番を振り、各セクションについて「[JP_Composition_GroupNo](StructureDefinition-jp-composition-groupno.md)」拡張を使用してその連番を記述することで、どの記事グループに属するかを識別できるようにする。記事グループが１つしかない場合はこの拡張は省略することができる。

記事グループが２つあるインスタンス例を示す。

```
  "section": [ {
    "extension": [ {
      "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_GroupNo",
      "valueInteger": 1
    } ],
    "title": "Problems Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "11450-4",
        "display": "Problems Section"
      } ]
    },
    "entry": [ {
      "reference": "Condition/00000040.-3.0",
      "display": "D#0　全体に関係 (医師)"
    } ]
  }, {
    "extension": [ {
      "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_GroupNo",
      "valueInteger": 1
    } ],
    "title": "Objective Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "61149-1",
        "display": "Objective Section"
      } ]
    },
    "text": {
      "status": "additional",
      "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>臥床がちに過ごす。顔色不良。バイタルは著変無し。本日心内受診予定であったが、混んでいたため、明日に変更となる。</p></div>"
    }
  },{
    "extension": [ {
      "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_GroupNo",
      "valueInteger": 2
    } ],
    "title": "Problems Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "11450-4",
        "display": "Problems Section"
      } ]
    },
    "entry": [ {
      "reference": "Condition/00000040.3.0",
      "display": "D#1　ＲＳウイルス肺炎"
    } ]
  },{
    "extension": [ {
      "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_GroupNo",
      "valueInteger": 2
    } ],
    "title": "Objective Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "61149-1",
        "display": "Objective Section"
      } ]
    },
    "text": {
      "status": "additional",
      "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>ﾊﾟｯﾁﾃｽﾄ施行する。25日判定とする。掻痒感出現時は伝えるように話す。</p></div>"
    }
  },{
    "extension": [ {
      "url": "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Composition_GroupNo",
      "valueInteger": 2
    } ],
    "title": "Objective Section",
    "code": {
      "coding": [ {
        "system": "http://loinc.org",
        "code": "61149-1",
        "display": "Objective Section"
      } ]
    },
    "text": {
      "status": "additional",
      "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>尿混濁あるため〇〇Ｄｒよりﾊﾟﾝｽﾎﾟﾘﾝの処方あり。</p></div>"
    }
  } ]

```

## その他、参考文献・リンク等

1. C-CDA on FHIR Progress Note[https://hl7.org/fhir/us/ccda/StructureDefinition-Progress-Note.html](https://hl7.org/fhir/us/ccda/StructureDefinition-Progress-Note.html)
1. JAHIS地域医療連携における経過記録構造化記述規約 Ver.1.0[https://www.jahis.jp/files/user/04_JAHIS%20standard/17-007_JAHIS%E5%9C%B0%E5%9F%9F%E5%8C%BB%E7%99%82%E9%80%A3%E6%90%BA%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E7%B5%8C%E9%81%8E%E8%A8%98%E9%8C%B2%E6%A7%8B%E9%80%A0%E5%8C%96%E8%A8%98%E8%BF%B0%E8%A6%8F%E7%B4%84Ver.1.0.pdf](https://www.jahis.jp/files/user/04_JAHIS%20standard/17-007_JAHIS%E5%9C%B0%E5%9F%9F%E5%8C%BB%E7%99%82%E9%80%A3%E6%90%BA%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E7%B5%8C%E9%81%8E%E8%A8%98%E9%8C%B2%E6%A7%8B%E9%80%A0%E5%8C%96%E8%A8%98%E8%BF%B0%E8%A6%8F%E7%B4%84Ver.1.0.pdf)

本実装ガイドへのご質問・ご指摘については、
[GitHub Issue](https://github.com/jami-fhir-jp-wg/jp-core-v1x/issues)および
[GitHub PullRequest](https://github.com/jami-fhir-jp-wg/jp-core-v1x/pulls)にて受け付けている。

## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "jp-composition-clinicalnote-soap",
  "url" : "http://jpfhir.jp/fhir/core/StructureDefinition/JP_Composition_ClinicalNote_SOAP",
  "version" : "1.3.0-dev",
  "name" : "JP_Composition_ClinicalNote_SOAP",
  "title" : "JP Core Composition ClinicalNote SOAP Profile",
  "status" : "active",
  "date" : "2026-11-01",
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
  "description" : "このプロファイルは、Compositionリソースに対して、SOAP形式の経過記録等に関する情報を送受信するための制約と拡張を定めたものである。",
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
  "baseDefinition" : "http://jpfhir.jp/fhir/core/StructureDefinition/JP_Composition_ClinicalNote_Common",
  "derivation" : "constraint",
  "differential" : {
    "element" : [
      {
        "id" : "Composition",
        "path" : "Composition",
        "short" : "SOAP形式の経過記録等に関する詳細な情報",
        "definition" : "SOAP形式の経過記録等に関する詳細な情報"
      },
      {
        "id" : "Composition.type",
        "path" : "Composition.type",
        "short" : "記録の種別",
        "definition" : "記録の種別を表すコード。",
        "mustSupport" : true,
        "binding" : {
          "strength" : "preferred",
          "valueSet" : "http://jpfhir.jp/fhir/core/ValueSet/JP_Composiiton_Type_ClinicalNote_SOAP_VS"
        }
      },
      {
        "id" : "Composition.type.coding.system",
        "path" : "Composition.type.coding.system",
        "min" : 1
      },
      {
        "id" : "Composition.type.coding.code",
        "path" : "Composition.type.coding.code",
        "min" : 1
      },
      {
        "id" : "Composition.section",
        "path" : "Composition.section",
        "slicing" : {
          "discriminator" : [
            {
              "type" : "value",
              "path" : "code"
            }
          ],
          "rules" : "open"
        }
      },
      {
        "id" : "Composition.section:problems",
        "path" : "Composition.section",
        "sliceName" : "problems",
        "label" : "Problems Section",
        "short" : "Problems Section",
        "min" : 0,
        "max" : "*",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:problems.code",
        "path" : "Composition.section.code",
        "patternCodeableConcept" : {
          "coding" : [
            {
              "system" : "http://loinc.org",
              "code" : "11450-4"
            }
          ]
        }
      },
      {
        "id" : "Composition.section:problems.entry",
        "path" : "Composition.section.entry",
        "type" : [
          {
            "code" : "Reference",
            "targetProfile" : [
              "http://jpfhir.jp/fhir/core/StructureDefinition/JP_Condition"
            ]
          }
        ]
      },
      {
        "id" : "Composition.section:problems.entry.display",
        "path" : "Composition.section.entry.display",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:subjective",
        "path" : "Composition.section",
        "sliceName" : "subjective",
        "label" : "Subjective Section",
        "short" : "Subjective Section",
        "min" : 0,
        "max" : "*",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:subjective.code",
        "path" : "Composition.section.code",
        "patternCodeableConcept" : {
          "coding" : [
            {
              "system" : "http://loinc.org",
              "code" : "61150-9"
            }
          ]
        }
      },
      {
        "id" : "Composition.section:subjective.text",
        "path" : "Composition.section.text",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:objective",
        "path" : "Composition.section",
        "sliceName" : "objective",
        "label" : "Objective Section",
        "short" : "Objective Section",
        "min" : 0,
        "max" : "*",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:objective.code",
        "path" : "Composition.section.code",
        "patternCodeableConcept" : {
          "coding" : [
            {
              "system" : "http://loinc.org",
              "code" : "61149-1"
            }
          ]
        }
      },
      {
        "id" : "Composition.section:objective.text",
        "path" : "Composition.section.text",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:assessment",
        "path" : "Composition.section",
        "sliceName" : "assessment",
        "label" : "Assessment Section",
        "short" : "Assessment Section",
        "min" : 0,
        "max" : "*",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:assessment.code",
        "path" : "Composition.section.code",
        "patternCodeableConcept" : {
          "coding" : [
            {
              "system" : "http://loinc.org",
              "code" : "51848-0"
            }
          ]
        }
      },
      {
        "id" : "Composition.section:assessment.text",
        "path" : "Composition.section.text",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:plan",
        "path" : "Composition.section",
        "sliceName" : "plan",
        "label" : "Plan Section",
        "short" : "Plan Section",
        "min" : 0,
        "max" : "*",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:plan.code",
        "path" : "Composition.section.code",
        "patternCodeableConcept" : {
          "coding" : [
            {
              "system" : "http://loinc.org",
              "code" : "18776-5"
            }
          ]
        }
      },
      {
        "id" : "Composition.section:plan.text",
        "path" : "Composition.section.text",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:additional",
        "path" : "Composition.section",
        "sliceName" : "additional",
        "label" : "Additional Documentation Section",
        "short" : "Additional Documentation Section",
        "min" : 0,
        "max" : "*",
        "mustSupport" : true
      },
      {
        "id" : "Composition.section:additional.code",
        "path" : "Composition.section.code",
        "patternCodeableConcept" : {
          "coding" : [
            {
              "system" : "http://loinc.org",
              "code" : "77599-9"
            }
          ]
        }
      },
      {
        "id" : "Composition.section:additional.text",
        "path" : "Composition.section.text",
        "mustSupport" : true
      }
    ]
  }
}

```
