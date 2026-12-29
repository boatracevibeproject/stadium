# BVP Stadium

[![php](https://poser.pugx.org/bvp/stadium/require/php)](https://packagist.org/packages/bvp/stadium)
[![stable](https://poser.pugx.org/bvp/stadium/v/stable)](https://packagist.org/packages/bvp/stadium)
[![license](https://poser.pugx.org/bvp/stadium/license)](https://packagist.org/packages/bvp/stadium)

[![test](https://github.com/boatracevibeproject/stadium/actions/workflows/test.yml/badge.svg)](https://github.com/boatracevibeproject/stadium/actions/workflows/test.yml)
[![lint](https://github.com/boatracevibeproject/stadium/actions/workflows/lint.yml/badge.svg)](https://github.com/boatracevibeproject/stadium/actions/workflows/lint.yml)
[![psalm](https://github.com/boatracevibeproject/stadium/actions/workflows/psalm.yml/badge.svg)](https://github.com/boatracevibeproject/stadium/actions/workflows/psalm.yml)
[![audit](https://github.com/boatracevibeproject/stadium/actions/workflows/audit.yml/badge.svg)](https://github.com/boatracevibeproject/stadium/actions/workflows/audit.yml)
[![keepalive](https://github.com/boatracevibeproject/stadium/actions/workflows/keepalive.yml/badge.svg)](https://github.com/boatracevibeproject/stadium/actions/workflows/keepalive.yml)
[![dependabot-updates](https://github.com/boatracevibeproject/stadium/actions/workflows/dependabot/dependabot-updates/badge.svg)](https://github.com/boatracevibeproject/stadium/actions/workflows/dependabot/dependabot-updates)

BVP Stadium は、全 24 のボートレース場の番号・名称（漢字・ひらがな・カタカナ・英語）・公式サイトの URL を扱う PHP ライブラリです。

## 📦 Requirements

- php: ^8.1

## 💾 Installation

```bash
composer require bvp/stadium
```

## ⚡ Usage

```php
use BVP\Stadium\Stadium;

Stadium::from(1); // Enums\Stadium::kiryu
Stadium::from('桐生'); // Enums\Stadium::kiryu
Stadium::from('kiryu'); // Enums\Stadium::kiryu

Stadium::from(1)->name(); // 'ボートレース桐生'
Stadium::from(1)->shortName(); // '桐生'
Stadium::from(1)->hiraganaName(); // 'ぼーとれーすきりゅう'
Stadium::from(1)->katakanaName(); // 'ボートレースキリュウ'
Stadium::from(1)->englishName(); // 'kiryu'
Stadium::from(1)->url(); // 'http://www.kiryu-kyotei.com/'
Stadium::from(1)->toArray(); // 上の値をまとめた配列
```

| メソッド | 説明 |
|---|---|
| `Stadium::from($value)` | 番号または名称から取得（番号を先に試す） |
| `Stadium::fromNumber($number)` | 番号（1〜24）から取得 |
| `Stadium::fromName($name)` | 名称（正式名・短縮名・ひらがな・カタカナ・英語）から取得 |

該当する場が無いときは、どのメソッドも `null` を返します。

## 📄 License

BVP Stadium は [MIT license](LICENSE) の元で公開されています。
