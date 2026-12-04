# Release notes

## 0.65.0-0002

- en: Fix the blank music shared-folder list in the install and upgrade wizards on DSM 7.2.1
- zh-TW: 修正 DSM 7.2.1 安裝與升級精靈的音樂共用資料夾清單空白問題
- zh-CN: 修复 DSM 7.2.1 安装和升级向导中的音乐共享文件夹列表为空的问题
- ja: DSM 7.2.1 のインストールおよびアップグレードウィザードで音楽用の共有フォルダー一覧が空になる問題を修正
- ko: DSM 7.2.1의 설치 및 업그레이드 마법사에서 음악 공유 폴더 목록이 비어 있는 문제 수정
- de: Leere Liste freigegebener Musikordner im Installations- und Upgrade-Assistenten von DSM 7.2.1 korrigieren
- fr: Corriger la liste vide des dossiers partagés de musique dans les assistants d’installation et de mise à niveau de DSM 7.2.1
- es: Corregir la lista vacía de carpetas compartidas de música en los asistentes de instalación y actualización de DSM 7.2.1
- it: Correggere l’elenco vuoto delle cartelle musicali condivise nelle procedure di installazione e aggiornamento di DSM 7.2.1

## 0.65.0-0001

- en: Fix the blank shared-folder list in the DSM 7.2.1 install wizard and update to Navidrome 0.65.0 with Subsonic API keys, playback improvements and security fixes
- zh-TW: 修正 DSM 7.2.1 安裝精靈的共用資料夾清單空白問題，並更新至 Navidrome 0.65.0，新增 Subsonic API 金鑰、改善播放並修正安全性問題
- zh-CN: 修复 DSM 7.2.1 安装向导的共享文件夹列表为空的问题，并更新至 Navidrome 0.65.0，新增 Subsonic API 密钥、改善播放并修复安全问题
- ja: DSM 7.2.1 のインストールウィザードで共有フォルダー一覧が空になる問題を修正し、Subsonic API キーの追加、再生の改善、セキュリティ修正を含む Navidrome 0.65.0 に更新
- ko: DSM 7.2.1 설치 마법사에서 공유 폴더 목록이 비어 있는 문제를 수정하고 Subsonic API 키, 재생 개선 및 보안 수정이 포함된 Navidrome 0.65.0으로 업데이트
- de: Die leere Liste freigegebener Ordner im Installationsassistenten von DSM 7.2.1 korrigieren und auf Navidrome 0.65.0 mit Subsonic-API-Schlüsseln, verbesserter Wiedergabe und Sicherheitskorrekturen aktualisieren
- fr: Corriger la liste vide des dossiers partagés dans l’assistant d’installation de DSM 7.2.1 et passer à Navidrome 0.65.0, qui ajoute les clés API Subsonic, améliore la lecture et corrige des problèmes de sécurité
- es: Corregir la lista vacía de carpetas compartidas en el asistente de instalación de DSM 7.2.1 y actualizar a Navidrome 0.65.0, con claves de API de Subsonic, mejoras de reproducción y correcciones de seguridad
- it: Correggere l’elenco vuoto delle cartelle condivise nella procedura guidata di installazione di DSM 7.2.1 e aggiornare a Navidrome 0.65.0, con chiavi API Subsonic, miglioramenti alla riproduzione e correzioni di sicurezza

## 0.64.2-0017

- en: Install wizard: port conflicts only warn; shared folder selection fixed
- zh-TW: 安裝精靈：連接埠衝突僅顯示警告；修正共享資料夾選取
- zh-CN: 安装向导：端口冲突仅显示警告；修复共享文件夹选择
- ja: インストールウィザード：ポートの競合は警告のみ表示し、共有フォルダーの選択を修正
- ko: 설치 마법사: 포트 충돌은 경고만 표시하며 공유 폴더 선택 문제 수정
- de: Installationsassistent: Portkonflikte zeigen nur eine Warnung an; Auswahl freigegebener Ordner korrigiert
- fr: Assistant d’installation : les conflits de ports affichent un avertissement ; sélection du dossier partagé corrigée

## 0.64.2-0010: SDK entry-gate migration

Built with SDK/App/templates 0.32.0, CLI 0.34.0 and executor v0.32.0.
Only `/rest`, `/share` use upstream authentication; all other browser paths retain the DSM entry gate.
Protected executor payloads changed: administrator approval is required again after upgrading.
No NAS installation or device acceptance was performed for this rebuild.

## 0.64.2-0009 — Redesigned DSM menu launch page

- The page shown when an App can't be opened from the DSM menu is redesigned and now explains when the App's port isn't reachable from outside
- 重新設計從 DSM 選單無法開啟 App 時顯示的頁面，並說明 App 的連接埠無法從外部連線的情況
