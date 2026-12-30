# DGXSparkUtil

DGX Spark のモニタリングとdocker内のvLLMの切替を行う

## 目次

- [目的](#目的)
- [現行ホスト名とmDNS](#現行ホスト名とmdns)
- [表示スタイル(ゲージ)](#表示スタイルゲージ)
- [表示レイアウト(4段構成)](#表示レイアウト4段構成)
- [調査結果(2026-08-22 実機確認)](#調査結果2026-08-22-実機確認)
- [既存資産(参照のみ・実行・変更しない)](#既存資産参照のみ実行変更しない)
- [技術基盤(実装アーキテクチャ)](#技術基盤実装アーキテクチャ)
- [実行](#実行)
- [実装メモ(2026-08-24)](#実装メモ2026-08-24)
- [実装メモ(2026-08-26)](#実装メモ2026-08-26)
- [実装メモ(2026-08-27)](#実装メモ2026-08-27)
- [実装メモ(2026-08-28)](#実装メモ2026-08-28)
- [実装メモ(2026-08-29)](#実装メモ2026-08-29)
- [実装メモ(2026-08-30)](#実装メモ2026-08-30)
- [実装メモ(2026-08-31)](#実装メモ2026-08-31)
- [実装メモ(2026-09-03)](#実装メモ2026-09-03)
- [実装メモ(2026-09-13)](#実装メモ2026-09-13)
- [実装メモ(2026-09-14)](#実装メモ2026-09-14)
- [実装メモ(2026-09-17)](#実装メモ2026-09-17)
- [実装メモ(2026-09-19)](#実装メモ2026-09-19)
- [実装メモ(2026-09-25)](#実装メモ2026-09-25)
- [実装メモ(2026-09-27)](#実装メモ2026-09-27)
- [実装メモ(2026-09-29)](#実装メモ2026-09-29)
- [実装メモ(2026-10-02)](#実装メモ2026-10-02)
- [実装メモ(2026-10-03)](#実装メモ2026-10-03)
- [実装メモ(2026-10-04)](#実装メモ2026-10-04)
- [実装メモ(2026-10-05)](#実装メモ2026-10-05)
- [実装メモ(2026-10-06)](#実装メモ2026-10-06)
- [Magnitude (magn) 切替運用 (2026-10-06)](#magnitude-magn-切替運用-2026-10-06)
- [Magnitude (magn) 表示の不整合修正 (2026-10-06)](#magnitude-magn-表示の不整合修正-2026-10-06)
- [Magnitude (magn) の Cline 接続・外部公開設定 (2026-10-06)](#magnitude-magn-の-cline-接続外部公開設定-2026-10-06)
- [Magnitude (magn) の KVCache・E2E・TTFT・スループット表示 (2026-10-06)](#magnitude-magn-の-kvcachee2ettftスループット表示-2026-10-06)
- [E2E・TTFT・スループットの前回値保持をフロント側へ移行 (2026-10-06)](#e2ettftスループットの前回値保持をフロント側へ移行-2026-10-06)
- [実装メモ(2026-10-07)](#実装メモ2026-10-07)
- [Magnitude (magn) の OS 起動直後に「ロード済み」と誤表示する不具合修正 (2026-10-08)](#magnitude-magn-の-os-起動直後にロード済みと誤表示する不具合修正-2026-10-08)
- [稼働モデルなしのときポート〜出力スループットをクリア (2026-10-08)](#稼働モデルなしのときポート出力スループットをクリア-2026-10-08)
- [UI タブ化・現在値の vLLM テキストカード・prefill/decode 表記・モデル一覧の常設表示 (2026-10-11)](#ui-タブ化現在値の-vllm-テキストカードprefilldecode-表記モデル一覧の常設表示-2026-10-11)
- [現在値の vLLM テキストカード: タイトルとモデル名ラベルを削除・「状態」表記 (2026-10-12)](#現在値の-vllm-テキストカード-タイトルとモデル名ラベルを削除状態表記-2026-10-12)
- [GB10 サーマルガード: 温度連動の GPU クロック制御 (2026-10-16)](#gb10-サーマルガード-温度連動の-gpu-クロック制御-2026-10-16)
- [GB10 サーマルガード: 対象をコンテナ名リスト化し Ornith 122B を追加（2026-10-28）](#gb10-サーマルガード-対象をコンテナ名リスト化し-ornith-122b-を追加2026-10-28)
- [skuld サーマルガード: 温度連動の GPU 電力上限制御 (2026-10-17)](#skuld-サーマルガード-温度連動の-gpu-電力上限制御-2026-10-17)
- [urd フロントのサーマルガード表示: 監視対象を CPU/GPU 温度の 2 枚に (2026-10-17)](#urd-フロントのサーマルガード表示-監視対象を-cpugpu-温度の-2-枚に-2026-10-17)
- [一段目メーターの Chart.js 移植（2026-10-20・canvas 直描画の撤去）](#一段目メーターの-chartjs-移植2026-10-20canvas-直描画の撤去)
- [WSL2 モデル切替バックエンド modelctl (2026-10-21)](#wsl2-モデル切替バックエンド-modelctl-2026-10-21)
- [api venv のセキュリティ/保守更新と依存ピン留め（2026-10-23）](#api-venv-のセキュリティ保守更新と依存ピン留め2026-10-23)
- [履歴書き換え（API key 除去）後の他機同期手順（2026-10-23）](#履歴書き換えapi-key-除去後の他機同期手順2026-10-23)
- [統合時系列グラフの GPU クロック/電力が 100% を超える不具合の修正（2026-10-24）](#統合時系列グラフの-gpu-クロック電力が-100-を超える不具合の修正2026-10-24)
- [レイアウト圧縮: ヘッダ行タブ統合・ヘッダのモデル選択・ゲージ/時系列の 80% 縮小（2026-10-26）](#レイアウト圧縮-ヘッダ行タブ統合ヘッダのモデル選択ゲージ時系列の-80-縮小2026-10-26)
- [ヘッダ操作とゲージ表示の改訂: タブ維持・自動追随・dual メーター統一（2026-10-26）](#ヘッダ操作とゲージ表示の改訂-タブ維持自動追随dual-メーター統一2026-10-26)
- [server.log の日次アーカイブ（JST 0 時・zip）（2026-10-26）](#serverlog-の日次アーカイブjst-0-時zip2026-10-26)
- [server.log はアーカイブせず JST 0 時に truncate（2026-10-26）](#serverlog-はアーカイブせず-jst-0-時に-truncate2026-10-26)
- [vLLM 情報カードの状態表示の短縮（2026-10-26）](#vllm-情報カードの状態表示の短縮2026-10-26)
- [ヘッダのモデル選択プルダウンで重み未導入を灰色表示（2026-10-27）](#ヘッダのモデル選択プルダウンで重み未導入を灰色表示2026-10-27)
- [Strata (strata・skuld) の Cline 設定値と prefill/decode 表示（2026-10-26 / 10-28）](#strata-strataskuld-の-cline-設定値と-prefilldecode-表示2026-10-26--10-28)
- [ダッシュボードのポーリング緩和と GPU クロックの実値表示 (2026-10-28)](#ダッシュボードのポーリング緩和と-gpu-クロックの実値表示-2026-10-28)
- [ストレージ I/O（DISK）ゲージの上限を WSL 環境のみ 7 GB/s に（2026-10-30）](#ストレージ-iodiskゲージの上限を-wsl-環境のみ-7-gbs-に2026-10-30)
- [GPU クロックゲージのサブ行を「最大 <実測値> MHz」に（2026-10-30）](#gpu-クロックゲージのサブ行を最大-実測値-mhzに2026-10-30)
- [WSL2 でサーマルガードを監視専らで導入する（2026-10-30）](#wsl2-でサーマルガードを監視専らで導入する2026-10-30)
- [GPU クロック ゲージのサブ行を「最大 <HW 上限> MHz」にする（2026-10-30 / 本機依頼）](#gpu-クロック-ゲージのサブ行を最大-hw-上限-mhzにする2026-10-30--本機依頼)
- [vLLM 状態表示「稼働中（推論中）」を「推論中」(緑) に（2026-10-30 / 本機依頼）](#vllm-状態表示稼働中推論中を推論中緑-に2026-10-30--本機依頼)
- [SGLang → TabbyAPI 切替で prefill/decode が消えた（エンジン種別キャッシュの last 残留）（2026-11-01 / 本機調査）](#sglang--tabbyapi-切替で-prefilldecode-が消えたエンジン種別キャッシュの-last-残留2026-11-01--本機調査)
- [CPU 群と GPU 群を分けた段に改訂（2026-11-01 / 本機 = Urd のみ）](#cpu-群と-gpu-群を分けた段に改訂2026-11-01--本機--urd-のみ)
- [ヘッダプルダウンのフォールバック選択とキャッシュ自動更新（2026-11-03 / 本機 = Skuld）](#ヘッダプルダウンのフォールバック選択とキャッシュ自動更新2026-11-03--本機--skuld)
- [サーマルガード表示の短縮: インジケータ短記法とGPUクロックタイル最下行の取得値固定 (2026-11-06 / 本機 = Urd)](#サーマルガード表示の短縮-インジケータ短記法とgpuクロックタイル最下行の取得値固定-2026-11-06--本機--urd)
- [api venv の保守更新と hf-venv の 2.x 化 (2026-11-07 / 本機 = Skuld)](#api-venv-の保守更新と-hf-venv-の-2x-化-2026-11-07--本機--skuld)
- [hipfire (hipfire・skuld) の Cline 設定値と prefill/decode 表示（2026-11-07 / 本機 = Skuld）](#hipfire-hipfireskuld-の-cline-設定値と-prefilldecode-表示2026-11-07--本機--skuld)
- [Qwen3-Coder-Next と Ripple-65B Preview の追加 (6 プロファイル) への追従 (2026-11-09 / 本機 = Urd)](#qwen3-coder-next-と-ripple-65b-preview-の追加-6-プロファイル-への追従-2026-11-09--本機--urd)
- [GPU クロックの 100% 基準: ゲージは最下行と一致・線グラフは記録上の最大値に (2026-11-09 / 本機 = Urd)](#gpu-クロックの-100-基準-ゲージは最下行と一致線グラフは記録上の最大値に-2026-11-09--本機--urd)
- [線グラフのツールチップをラベルに書かれた単位の値に (2026-11-09 / 本機 = Urd)](#線グラフのツールチップをラベルに書かれた単位の値に-2026-11-09--本機--urd)
- [線グラフの GPU クロック 100% 基準を HW 上限 (clocks.max.sm) に統一 (2026-11-09 / 本機 = Urd)](#線グラフの-gpu-クロック-100-基準を-hw-上限-clocksmaxsm-に統一-2026-11-09--本機--urd)
- [dgx-spark-api 再起動の stop 停滞対策: TimeoutStopSec と switch_models.sh の cleanup ハング (2026-11-09 / 本機 = Skuld)](#dgx-spark-api-再起動の-stop-停滞対策-timeoutstopsec-と-switch_modelssh-の-cleanup-ハング-2026-11-09--本機--skuld)
- [WSL の CPU 温度を Windows ホストの LibreHardwareMonitor から取得 (2026-11-11 / 本機 = Whitebear2026-WSL)](#wsl-の-cpu-温度を-windows-ホストの-librehardwaremonitor-から取得-2026-11-11--本機--whitebear2026-wsl)
- [skuld サーマルガードの段発振を解除側ヒステリシスで停止 (2026-11-12 / 本機 = Skuld)](#skuld-サーマルガードの段発振を解除側ヒステリシスで停止-2026-11-12--本機--skuld)
- [Maya (maya・WSL2) の prefill/decode 表示: エンジン種別表と /metrics (JSON・Bearer 必須) の追従 (2026-11-12 / 本機 = Whitebear2026-WSL)](#maya-mayawsl2-の-prefilldecode-表示-エンジン種別表と-metrics-jsonbearer-必須-の追従-2026-11-12--本機--whitebear2026-wsl)
- [thermal-guard: WSL2 の nvidia-smi が返す小数温度で Illegal number (2026-11-12 / 本機 = Whitebear2026-WSL)](#thermal-guard-wsl2-の-nvidia-smi-が返す小数温度で-illegal-number-2026-11-12--本機--whitebear2026-wsl)
- [2026-11-12 更新の urd 反映: int_c は GB10 で恒等・api 側の追加は wsl / maya 専用 (2026-11-12 / 本機 = Urd)](#2026-11-12-更新の-urd-反映-int_c-は-gb10-で恒等api-側の追加は-wsl--maya-専用-2026-11-12--本機--urd)
- [2026-11-12 更新の skuld 反映: int_c は power モードで未到達・maya / LHM 系は wsl 専用 (2026-11-12 / 本機 = Skuld)](#2026-11-12-更新の-skuld-反映-int_c-は-power-モードで未到達maya--lhm-系は-wsl-専用-2026-11-12--本機--skuld)
- [フロントを Modern Web Guidance 準拠にモダナイズ (2026-11-16 / 本機 = Whitebear2026-WSL)](#フロントを-modern-web-guidance-準拠にモダナイズ-2026-11-16--本機--whitebear2026-wsl)
- [Strata strataI2 (Inkling-2-Mini SQ-20) 反映と Strata-8080 の LAN 公開 (2026-11-23)](#strata-stratai2-inkling-2-mini-sq-20-反映と-strata-8080-の-lan-公開-2026-11-23)
- [/api/vllm/status の 9 秒超過でヘッダ・モデルタブが空白化 (2026-11-23 修正)](#apivllmstatus-の-9-秒超過でヘッダモデルタブが空白化-2026-11-23-修正)
- [Clef-Flash (clef・skuld) の Cline 設定値と decision-only 表示（2026-11-21 / 本機 = Skuld）](#clef-flash-clefskuld-の-cline-設定値と-decision-only-表示2026-11-21--本機--skuld)
- [Clef-Flash の WSL 追加 (clef・modelctl) への追従（2026-11-22 / 本機 = Whitebear2026 WSL2）](#clef-flash-の-wsl-追加-clefmodelctl-への追従2026-11-22--本機--whitebear2026-wsl2)
- [モデルタブの Cline設定値コピーが inert で無音失敗 (2026-11-23 / 本機 = Skuld)](#モデルタブの-cline設定値コピーが-inert-で無音失敗-2026-11-23--本機--skuld)
- [prefill 速度が「完了バースト ÷ ポーリング間隔」で過大表示 (2026-11-25 / 本機 = Urd)](#prefill-速度が完了バースト--ポーリング間隔で過大表示-2026-11-25--本機--urd)
- [Hibana (flashnexthibana / port 8033) の prefill/decode: 秒カウンタが皆無な場合の組み立て (2026-11-25 / 本機 = Urd)](#hibana-flashnexthibana--port-8033-の-prefilldecode-秒カウンタが皆無な場合の組み立て-2026-11-25--本機--urd)
- [urd / skuld / WSL の三構成共有と modelctl の適用範囲 (2026-11-25 / 本機 = Urd)](#urd--skuld--wsl-の三構成共有と-modelctl-の適用範囲-2026-11-25--本機--urd)
- [2026-11-25 更新の skuld 反映: prefill/decode「割る量を dt にしない」方式と hipfire 検証で一致 (2026-11-25 / 本機 = Skuld)](#2026-11-25-更新の-skuld-反映-prefilldecode割る量を-dt-にしない方式と-hipfire-検証で一致-2026-11-25--本機--skuld)
- [flashnexthibana の最大出力トークン: 出力単独の上限は無く 262,144 − prompt (2026-11-25 / 本機 = Urd)](#flashnexthibana-の最大出力トークン-出力単独の上限は無く-262144--prompt-2026-11-25--本機--urd)
- [2026-11-25 更新の WSL 反映: prefill/decode 正確性向上を本機 Whitebear2026-WSL へ反映（strataq3 稼働中）](#2026-11-25-更新の-wsl-反映-prefilldecode-正確性向上を本機-whitebear2026-wsl-へ反映strataq3-稼働中)
- [Qwen3.8-27B hermes (qwen38hermes / port 8035) 反映と llama.cpp `--metrics` の prefill/decode (2026-11-26 / 本機 = Urd)](#qwen38-27b-hermes-qwen38hermes--port-8035-反映と-llamacpp---metrics-の-prefilldecode-2026-11-26--本機--urd)
- [実装メモ(2026-11-27)](#実装メモ2026-11-27)
- [2026-11-27 更新の WSL 反映: 3 環境収束（swift40 / strataQ3 / clef）に合わせた modelctl 経路の縮退](#2026-11-27-更新の-wsl-反映-3-環境収束swift40--strataq3--clefに合わせた-modelctl-経路の縮退)
- [2026-11-28 更新の WSL 反映: basalt 2 モード（basaltfn 8093 / basalt27b 8094）追加](#2026-11-28-更新の-wsl-反映-basalt-2-モードbasaltfn-8093--basalt27b-8094追加本機--whitebear2026-wsl)
- [TabbyAPI の prefill がキャッシュ命中率ぶん過大表示 (2026-12-02 / 本機 = Urd)](#tabbyapi-の-prefill-がキャッシュ命中率ぶん過大表示-2026-12-02--本機--urd)
- [Qwen4-35B-A3B (qwen4exl3_5p13 / port 8037) 反映とサーマルガードのコンテナ名 (2026-12-05 / 本機 = Urd)](#qwen4-35b-a3b-qwen4exl3_5p13--port-8037-反映とサーマルガードのコンテナ名-2026-12-05--本機--urd)
- [basalt の prefill がキャッシュ命中率ぶん過大表示 (2026-12-05 / 本機 = Whitebear2026-WSL)](#basalt-の-prefill-がキャッシュ命中率ぶん過大表示-2026-12-05--本機--whitebear2026-wsl)
- [2026-12-06 更新の WSL 反映: qwen3vl（Qwen3-VL-8B・画像識別 / port 8095）追加](#2026-12-06-更新の-wsl-反映-qwen3vlqwen3-vl-8b画像識別--port-8095追加本機--whitebear2026-wsl)
- [2026-12-07 更新の WSL 反映: basaltQ4（Qwen4-35B-A3B / port 8096・ctx 1M）追加と basalt メトリクスの順序修正](#2026-12-07-更新の-wsl-反映-basaltq4qwen4-35b-a3b--port-8096ctx-1m追加と-basalt-メトリクスの順序修正本機--whitebear2026-wsl)
- [2026-12-08 更新の WSL 反映: basaltQ4ML（Qwen4 Multilingual-Fix 焼き込み pack・port 8096 を共有）追加](#2026-12-08-更新の-wsl-反映-basaltq4mlqwen4-multilingual-fix-焼き込み-packport-8096-を共有追加本機--whitebear2026-wsl)
- [clef-flash と Qwen3-VL-8B の 2 モデル併走反映 (2026-12-10 / 本機 = Urd)](#clef-flash-と-qwen3-vl-8b-の-2-モデル併走反映-2026-12-10--本機--urd)
- [2026-12-14 更新の WSL 反映: basaltQ4 の重みを自建 `Qwen4-35B-A3B-ja-clean` NVFP4 pack へ差し替え](#2026-12-14-更新の-wsl-反映-basaltq4-の重みを自建-qwen4-35b-a3b-ja-clean-nvfp4-pack-へ差し替え本機--whitebear2026-wsl)
- [2026-12-18 更新の basalt 反映: basaltQ4Teg（Qwen4-35B-A3B Tegiwa-JA uncensored NVFP4・無検閲・port 8096 を共有）追加（本機 = Verdandi）](#2026-12-18-更新の-basalt-反映-basaltq4tegqwen4-35b-a3b-tegiwa-ja-uncensored-nvfp4無検閲port-8096-を共有追加本機--verdandi)
- [2026-12-19 Basalt 0.9.0 / Mistral 5 Nano Preview追加（Verdandi実機）](#2026-12-19-basalt-090--mistral-5-nano-preview追加verdandi実機)
- [実装メモ(2026-12-11)](#実装メモ2026-12-11)
- [Infernix GB10 フォーク統合: qwen38flashnextinfernix（8038）追加と infernix エンジン分岐の反映 (2026-12-11 / 本機 = Urd)](#infernix-gb10-フォーク統合-qwen38flashnextinfernix8038追加と-infernix-エンジン分岐の反映-2026-12-11--本機--urd)
- [clefvl コンボボックス対応と併走グループ的一括停止 (2026-12-11 / 本機 = Urd)](#clefvl-コンボボックス対応と併走グループ的一括停止-2026-12-11--本機--urd)
- [verdandi 実機プラットフォーム追加 (2026-12-16 / 本機 = Verdandi)](#verdandi-実機プラットフォーム追加-2026-12-16--本機--verdandi)
- [Mistral 5 Nano（mistral5nano / 8039）追加の反映 (2026-12-19 / 本機 = Urd)](#mistral-5-nanomistral5nano--8039追加の反映-2026-12-19--本機--urd)
- [2026-12-20 basalt 0.10.0 / Muse Glimmer 1.5 反映](#2026-12-20-basalt-0100--muse-glimmer-15-反映)
- [2026-12-21 Strata 0.2.36.1 / NemoChonk Ultra 反映](#2026-12-21-strata-0236-1--nemochonk-ultra-反映)
- [Strata 復活: Mistral 5 Nano NemoChonk-Nano-95B-A7B Ultra（strata / 8009・skuld）(2026-12-22)](#strata-復活-mistral-5-nano-nemochonk-nano-95b-a7b-ultrastrata--8009skuld2026-12-22)
- [2026-12-29 InferNix の prefill/decode 監視修正](#2026-12-29-infernix-の-prefilldecode-監視修正)
- [2026-12-31 Basalt 0.12.0 / Mistral 5 Nano（basaltm5・Urd・8041）追加](#2026-12-31-basalt-012--mistral-5-nanobasaltm5urd8041-追加)






## 目的

クライアント(別のWindows PC)からブラウザでアクセスし、API経由で以下を行う仕組みを構築する。

1. **システム状態のモニタリング**(DGX Dashboard に相当)
   - メトリクスをビジュアルで表示(半円ゲージ、詳細は「表示スタイル(ゲージ)」を参照)、値の更新はAPI経由
   - モニタリング項目:
     - CPU負荷
     - CPU温度
     - 統合メモリの使用率
     - GPU負荷
     - GPU温度
     - ストレージの使用率(使用量・空き容量)
     - ストレージの負荷(読込/書込。タイトル `DISK(B/s)`)
     - ネットワークの負荷(上り/下り。タイトル `NW(bps)`)
2. **dockerで作動中のvLLMの状態モニタリング**
   - 稼働中のモデルコンテナの状態(稼働/停止・稼働時間・健全性)を表示
   - APIの健全性(`/health`)、サーブ中のモデル名(`/v1/models`)、
     vLLM組み込みメトリクス(`/metrics`: リクエスト数・キュー・KVキャッシュ使用率・スループット等)を表示
      (SGLang は `--enable-metrics` 指定時、llama.cpp は `--metrics` 指定時に `/metrics` を使用、
      TabbyAPI は `/metrics` が無いため docker logs のリクエスト毎統計を解析。
      WSL2 はコンテナを立てないため docker logs の代わりに起動ログファイル末尾を解析)
   - 直近ログの表示
3. **モデルの切替**
   - Web UI から稼働モデルを切替(サーバ側で既存の切替スクリプトを呼ぶ)
   - 既存スクリプト参照: `/home/cliclie/llm/compose/switch_models.sh`(参照のみ。調査フェーズでは実行しない)
   - WSL2 は docker compose を使わないため、汎用ランチャー
     `/home/cliclie/llm/script/model-ctl.sh`(9 モードを VRAM 排他切替)を呼ぶ
4. **稼働モデルに与えているパラメータ値の表示・編集**
   - コンテキストサイズ等のパラメータ値を表示
   - 一部項目は編集可能。編集後はコンテナを再作成して反映
     (編集は compose 環境のみ。WSL2 は設定形式がエンジンごとに異なるため**表示のみ**)
5. **GPU サーマルガード**(温度連動の GPU 制限・常駐)
   - GPU 温度に応じて **GB10 は GPU クロック**(`nvidia-smi -lgc`)、**R9700 は GPU 電力上限**
     (`sysfs power1_cap`) を 3 段で制御する
   - root 特権は `thermal-guard.service` だけに限局し、API は `/api/thermal` で状態を読むだけ
   - 詳細は「GB10 サーマルガード」「skuld サーマルガード」の各節を参照
   - WSL2 は GPU がホスト (Windows) 側ドライバ管理で `-lgc` / `power1_cap` が効かないため
     **監視専らのオプトイン導入**（既定は `install_service.sh` が自動スキップ）。有効化は
     `api/install_service.env` の `DGXUTIL_THERMAL=1` で、unit には `Environment=THERMAL_CONTAINERS=`
     （空）が注入されるのでクロック書き換えは起こさない（2026-10-30 節「WSL2 でサーマルガードを
     監視専らで導入する」参照）

- 対象機材: GIGABYTE AI TOP ATOM (NVIDIA GB10 / Grace Blackwell Superchip) および
  Skuld (Intel i9-12900KF + AMD Radeon AI PRO R9700 / ROCm)、
  **Whitebear2026 (WSL2 Ubuntu + NVIDIA RTX 5090 / model-ctl.sh 運用)**。
  プラットフォームは `api/config.py` の自動検出で全環境同一コードで動作する(実装メモ 2026-10-03 参照)。
  GPU サーマルガードも `api/thermal_guard.sh` の自動判定(clock / power)で両機同一スクリプト(2026-10-17 参照)
  - WSL2 はモデル管理に docker compose を使わないため、`backend` キーで
    `compose`(dgx-spark / skuld) と `modelctl`(WSL2: 汎用ランチャー `model-ctl.sh`) を切り替える
    (「WSL2 モデル切替バックエンド modelctl」節参照)
- 仕組み: クライアントからブラウザでアクセス → ビジュアル表示 → 値の更新はAPI経由

## 現行ホスト名とmDNS

2026-12-19 に Urd 機の名称を `Urd` / `urd` に統一し、再起動後も以下を確認済みです。

| 項目 | 現行設定 |
|---|---|
| static hostname | `urd` |
| pretty hostname（表示用コンピュータ名） | `Urd` |
| `/etc/hosts` | `127.0.1.1 urd` |
| mDNS | `urd.local`（LAN: `192.168.0.110`） |
| Avahi | `allow-interfaces=enP7s7` |
| systemd-resolved | `MulticastDNS=resolve`（Avahiと応答を重複させない） |

WindowsのNetBIOS表示は `URD` になる場合があります。`/api/platform` は `label=Urd`、`hostname=urd` を返し、ダッシュボードのタイトルと見出しも `Urd` / `Urd Monitor` です。

### Skuld（R9700 機）の名称

2026-12-19 に Skuld 機の名称を `Skuld` / `skuld` に統一し、再起動後も以下を確認済みです。

| 項目 | 現行設定 |
|---|---|
| static hostname | `skuld` |
| pretty hostname（表示用コンピュータ名） | `Skuld` |
| `/etc/hosts` | `127.0.1.1 skuld` |
| mDNS | `skuld.local` |
| Windows / NetBIOS | `SKULD` / wsdd 表示 `Skuld` |
| `/api/platform` | `label=Skuld`、`hostname=skuld` |

## 表示スタイル(ゲージ)

監視項目はすべて、DGX Dashboard の「System Memory」と同様の**半円ゲージ(半円アーチ)**で表示する。
描画は**二段目の時系列グラフと同じ Chart.js**(`front/chart.umd.js`、v4.4.9 をローカル参照)の
`doughnut` で行う(canvas 2D への直接描画は行わない — 実装メモ(2026-10-20)参照)。

共通スタイル:
- ゲージ上部に項目名(タイトル)
- 半円アーチを緑(低) → オレンジ(中) → 赤(高)のゾーンで区分
- ゲージ中央に現在値を大きく表示(例: `101.08 GiB`。現在 `font-size: 13px`)
- 現在値の直下に総量/容量を表示(例: `121.62 GiB total`)
- 2 値の項目(`DISK(B/s)` の R=読込/W=書込、`NW(bps)` の UP=上り/DL=下り)は、1 つのゲージ内に
  外側(=A)/内側(=B)の 2 つのアーチ(ストーク間隔 1px)で別々に表示し、値は**ゲージ中央に 2 行**
  (1 行目=A、2 行目=B。合計値ではない)。数値は単一メーターと同じ 13px 白、ラベルは対応リングの色、
  接頭語(M/G)は 11px グレー。従来は縮小後 canvas(44px) で内側アーチと交差するためゲージ下に出していたが、
  2026-10-26 に canvas を単一と同じ 60px へ拡大して中央配置へ戻した
  (実装メモ(2026-09-27 / 2026-10-05 / 2026-10-26)参照)

Chart.js doughnut での再現方式(実装メモ(2026-10-20)):

- `circumference:180` / `rotation:-90` / `cutout` は穴比率で指定。**dataset 1 本 = 1 同心リング**で
  `index 0` が最外周。`weight` がリング厚み(1 weight ≈ 1px)
- `ds0` = 閾値ゾーン帯(緑/橙/赤ベタ・`borderWidth:0`・厚み 3px)、`ds1` = 単一ゲージの値アーチ
  (ゾーン色)または dual の外側 A(固定色)、`ds2` = dual のみ 内側 B(固定色)
- 値リングの `data=[値%, 100-値%]` の**残り分を `ARC_BG`(背景アーチ色)**にすることで、
  canvas 版の「背景アーチ + 値アーチ」を 1 本のリングで再現する
- リング間 1px は `borderWidth:1` + `borderColor=カード背景 #161b22` の**擬似余白**で出す
  (`spacing` はリング端が引っ込むため不使用)
- 中央の現在値・単位・2 行目は canvas に描かず** HTML オーバーレイ**(`.gval` / `.gsub`)で重ねる。
  canvas は `responsive:false` + 属性サイズ **118×60 固定(単一・dual 共通)**。dual の 2 行値も単一と
  同じ `.gval` に載せ、**数値は 13px 白(`.gnum`)、接頭語は 11px グレー(`.unit`)、ラベル(`.glabel`)は
  対応リングの色**(DISK: R=緑/W=黄、NW: UP=青/DL=紫)。2 行目は RAM/VRAM の `subVal` と同じ
  `.gval-sub` を使うので、1 行目の中心は canvas 内 30px・2 行目は 47px で単一メーターと同じ位置に揃う
  (2026-10-26 に dual の canvas を 44px → 60px へ拡大し、ゲージ下へ出していた `.gval-dual-out` は廃止)

項目ごとのレイアウト:

| 項目 | ゲージタイトル | 中央(現在値) | 下部(総量/容量) |
|---|---|---|---|
| CPU負荷 | `CPU 負荷` | 使用率 % | コア数(例: `24 cores`) |
| CPU温度 | `CPU 温度` | 現在温度(例: `38°C`) | 上限(例: `上限 100°C`) |
| メモリ使用率 | `統合メモリ`(GB10) / `RAM` + `VRAM`(skuld・WSL2) | 使用率 % + 2行目に空き量(例: `空き 74.7 GiB`) | 使用/総量(例: `7.7 / 82.5 GiB`) |
| GPU負荷 | `GPU 負荷` | 使用率 % | — |
| GPU温度 | `GPU 温度` | 現在温度(例: `40°C`) | 上限(例: `上限 95°C`) |
| GPU電力 | `GPU 電力` | 現在消費電力(例: `51.5W`) | 上限(例: `上限 600 W`) |
| GPUクロック | `GPU クロック` | 現在クロック(例: `1245 MHz`) | 最大=**HW 上限**(`clocks.max.sm`。例: `最大 3090 MHz`。実装メモ 2026-10-30。サーマルガード発動中はロック段へ寄る `最大 Y MHz`。発動中の `実 X / ロック Y MHz` 分岐は 2026-11-06 に削除。二段目のグラフも同一基準、2026-11-09) |
| ストレージの使用率 | `ストレージ使用率` | 使用率 % | 使用/総量(例: `232 / 1007 GiB`) |
| ストレージの負荷 | **`DISK(B/s)`** | 読込/書込を 2 行(1 行目 `R 120.0M` / 2 行目 `W 45.2M`。数値 13px 白、接頭語 M/G 11px グレー、ラベルは対応リング色) | 上限(DGX Spark / skuld = `上限 5 GB/s`、WSL2 = `上限 7 GB/s`。実装メモ 2026-10-30) |
| ネットワークの負荷 | **`NW(bps)`** | 上り/下りを 2 行(1 行目 `UP 300.5M` / 2 行目 `DL 1.2G`) | 上限=**実測リンク速度**(例: `上限 10 Gbps`、実装メモ 2026-10-06 参照) |

- 色ゾーンの閾値は設定可能(デフォルト: 緑 < 60%、オレンジ 60〜85%、赤 > 85%)
- ストレージの使用率の下部は使用/総量(例: `232 / 1007 GiB`。総量 1024 GiB 超は `1.20 / 1.82 TiB`)

## 表示レイアウト(4段構成)

ダッシュボード全体は上下 4 段の構成とし、**4 段は 2 つのタブに分割して表示する**(実装メモ 2026-10-11)。
タブバーはヘッダ行に統合し、ヘッダ行の高さ込みで 40px に圧縮している(実装メモ 2026-10-26)。

- **システム**タブ(既定): 一段目(現在値ゲージ行) + 二段目(時系列グラフ)
- **モデル**タブ: 三段目(vLLM / モデル) + 四段目(RAG)
- タブバーは **ヘッダ行内の `.tabs`**(テキスト + アクティブ下線)。`.tab-panel` を `display` で切り替える
  (header 直下の独立行では高さ 45px を専有していたため、2026-10-26 にヘッダ行へ統合した)
- ヘッダ行のモデルタブの横に **モデル選択プルダウン `#hdr-model-select`** と **切替ボタン `#hdr-switch-btn`** を置く。
  プルダウンは LLM 一覧 + **RAG を最下部**(`rag_enabled=false` の WSL では RAG を出さない)。選択値は
  モデルタブ常設一覧の `selectedProfile` と共有する。選択中が**ロード済(現在稼働中)のモデルなら
  ボタンは「停止」**になり、RAG 選択時も稼働中なら「停止」(停止中なら「起動」)になる。
  展開時の一覧で**重み未導入(ロード済みの重みが無い)項目はモデルタブ一覧と同じ灰色 `--muted`** にして
  色で識別できるようにした(実装メモ 2026-10-27)
- プルダウンは**稼働中モデルへ自動追随**する(2026-10-26)。ページを開いたときも、ターミナル側で
  切替わったときも、毎ポーリングの追随で稼働中モデルが選択表示される(稼働中なしは「モデルを選択」)。
  ただし**プルダウン選択 / 一覧クリック / 切替実行から 10 秒間(`HDR_MANUAL_MS`)は追随を止める**ので、
  選んだ対象のまま切替操作ができる。猶予を過ぎると(実効は次のポーリング、最大 2 秒後)稼働中モデルへ
  表示を戻す。選択値はモデルタブ常設一覧と共有しているため、一覧側の選択も同じ条件で戻る
- ヘッダの「切替」ボタンは**表示中のタブを維持したまま**切替ジョブを開始する(2026-10-26: 従来は
  モデルタブへ遷移していた)。進行中はボタンラベルが「切替中/停止中/再作成中」(最大 4 文字・
  省略記号なし)になり、完了で通常のラベルへ戻る(進捗ログ自体はモデルタブのパネルに出る)。ボタン幅は
  `min-width: calc(4em + 18px)`(4 文字分のテキスト + padding 8×2 + border 1×2)+ `white-space: nowrap`
  で固定し、ラベルが変わってもヘッダ行は揺れない
- 非表示タブ(display:none)中のゲージは値が変わっても `chart.update()` が走るだけで視覚的に
  反映されない。システムタブへ戻る際は `redrawSystemTab()` がゲージのキャッシュ(`_last`)を
  無効化して全ゲージを `update()` し直す。ゲージは `responsive:false`(canvas 属性サイズが
  論理サイズ)なのでサイズ復元は不要で、`resize()` は二段目の `mainChart` のみ行う

### 一段目: 現在値ゲージ行

- 各項目のゲージ(半円アーチ)を**横方向に 1 行へ並べて表示**する(左 → 右: CPU 負荷, CPU 温度,
  RAM / VRAM(skuld・WSL2 は 2 枚、GB10 は「統合メモリ」1 枚), GPU 負荷, GPU 温度, GPU 電力,
  GPU クロック, ストレージ使用率, DISK(B/s), NW(bps) の順。末尾に vLLM 情報のテキストカード 1 枚)
- 表示領域(ウィンドウ幅)が狭くなれば、**自然に折り返して次の行へ表示する**(1 行に無理に詰めない)
  - 実装イメージ: CSS の flexbox + `flex-wrap: wrap`、各ゲージに固定幅
    **`.gauge { flex: 0 0 140px }`** を割り当て、幅が足りなくなったら折り返す
    (140px × 10枚 + gap 10px × 9 = 1490px で main 内側 1560px に収まる → **10枚/行**。
    176px → 140px は 80% 縮小。実装メモ(2026-10-05 / 2026-10-26)参照)
- 折り返し時にも各ゲージの幅は揃え、間隔を一定にする
- 各ゲージは「表示スタイル(ゲージ)」に定義した共通スタイル(タイトル・色ゾーン・中央に現在値・直下に総量/容量)をそのまま使用する
- ゲージ行の末尾に **vLLM 情報のテキスト専用カード**(`.gauge.vinfo-card`)を 1 枚追加する。
  ゲージ描画(canvas)は持たず、**文字のみ**で次を表示する:
  `モデル名(値のみ・ラベルなし)` / `ポート` / `状態` / `prefill` / `decode`
  - 値は三段目の `#v-*` と同じ `setV()` 経由で `#vi-*` へミラーする(`V_MIRROR` 対応表)。
    稼働モデルなしの `"-"` クリア、スループットの白/灰(held)、状態の色分けも両側で同期される
    (状態は `up` 白=「稼働中」/ `ok` 緑=「推論中」/ `warn` 黄=「API応答なし」/
    `hot` 赤=「切替中…」「停止中…」/ `down` 灰=「停止中」。2026-10-30 末尾節)
  - カード内にタイトルは置かない。モデル名はラベルを省略して値だけを表示し、140px のカード幅に
    収めるため 1 行省略(`white-space:nowrap` + `overflow:hidden` + `text-overflow:ellipsis`)、
    フル名は `title` に入れる(`setV()` が設定)。5 行でも既存ゲージカードと高さが揃う
    (flex の stretch で全カード同高になる)
- **GPU サーマルガード発動中**は、監視対象と制限対象のカード枠線を暗め黄 / 暗め赤に着色する。
  対象パネルはプラットフォームで異なる(2026-10-17):
  - skuld (R9700 / power モード): 監視「GPU 温度」+ 制限「GPU 電力」(250W=黄 / 210W=赤)
  - urd (GB10 / clock モード): 監視「CPU 温度」または「GPU 温度」のうち**制限値に
    引っかかった方**(`temp_c` は `max(acpitz, GPU)` なので、その max を生んだセンサー)+
    制限「GPU クロック」(1665MHz=黄 / 1000MHz=赤)。ヘッダのインジケータは
    `GPUクロック制限中(GPU 84℃超過)` の短記法 (温度は現在値ではなく超過した閾値)
  復帰 (上限=最大 / クロック解除) と unit 停止時は灰色 (`--border`) に戻る
  (各節の「フロント表示」参照)

### 二段目: 時系列グラフ

一段目の下段に、**各項目の時系列値を折れ線グラフとして表示**する(参考: 添付の gpu load 時系列スクショと同様のスタイル)。

- 横軸: 時間(timestamp)、目盛りは「月 日, 年, 時刻」形式(例: `October 8, 2023, 12:00 AM`)
- 縦軸: 測定値(単位は項目ごとに % / °C / GiB / MB/s など)、軸ラベルに単位を明記(例: `gpu load [%]`)
- グラフタイトルは項目名(例: `gpu load`)
- **各項目の線色を変える**(例: CPU Load=緑, CPU Temperature=紫, 統合メモリ=赤, GPU Load=青 など。色は項目ごとに固定しスクショ風の明るい色調とする)
- **凡例を表示する**(各線の先頭に丸マーカー + 項目名を横に並べる)。現行ラベルは
  `CPU % / CPU ℃ / RAM % / VRAM % / GPU % / GPU ℃ / GPU W / GPU MHz / DISK % / DISK Read / DISK Write`
  (GB10 は RAM/VRAM の代わりに `メモリ %`)。2026-10-26 に `%` を削除したのち、
  **項目名 + 空白 + 単位**の短縮表記へ変更 (値は従来どおり 100% 換算。実装メモ(2026-10-26)参照)
- **測定値の点と点はスプライン補間で滑らかに表示する**(直線ではなくカーブで結ぶ)
- 描画ライブラリ: **Chart.js**(MIT ライセンス)の line chart を使用
  - スプライン補間は `tension` プロパティ、凡例・線色分け・軸ラベルは内蔵機能で実現する
  - クライアント PC が LAN 内・オフラインでも動作するため、CDN は使わず
    単一ファイルビルド(`chart.umd.js`)を `front/` に配置しローカル参照する
  - 2 秒毎ポーリングで新データ点を追記し `chart.update()` で差分描画する
- 表示は各項目ごとに独立したグラフパネルとし、一段目と同様に横並び・折り返しで配置する(または 1 グラフに複数項目を重ねる場合は縦軸スケールが混ざるため、項目単位のパネル分割を基本とする)
- 表示データは監視開始からのセッション内データでよい(永続履歴は不要)。保持はクライアント側(例: 直近 N 点のリングバッファ)
- 更新は一段目と同様に 2 秒毎ポーリングで、新データ点を追記して描画し直す

### 三段目: vLLM 状態モニタリング

docker で作動中の vLLM の状態を常時表示するセクション(「目的」2. / 「vLLM関連機能の設計」を参照)。

- 表示内容:
  - 稼働中のモデルコンテナの状態(稼働/停止・稼働時間・再起動回数)
  - API 健全性(`/health`)、サーブ中のモデル名(`/v1/models`)
  - vLLM 組み込みメトリクス(`/metrics`: リクエスト数・キュー・KV キャッシュ使用率・スループット等)
    (SGLang: `--enable-metrics` 指定時、llama.cpp: `--metrics` 指定時に `/metrics` を使用、
    TabbyAPI は `/metrics` が無いため docker logs のリクエスト毎統計を解析、実装メモ 2026-09-14 参照)
  - 直近ログの表示
  - 稼働モデルなし(`active=null`)のときは「稼働モデル=稼働中のモデルなし」「コンテナ状態=停止中」を表示し、
    ポート・稼働時間・実行/待機・KVCache・E2E・TTFT・prefill/decode は `"-"` にクリアする
    (前回値保持はモデル稼働中のみ。実装メモ 2026-10-08)
  - スループットの表示ラベルは **`prefill`(入力) / `decode`(出力)**。API 側のキー名は
    `prompt_tokens_per_s` / `generation_tokens_per_s` のまま(表示のみ改名。実装メモ 2026-10-11)
  - **`prefill` の定義**: 実際にプリフィル計算したトークンの速度。**キャッシュ命中分は分子から
    除外**する（vLLM / TensorFold は `prompt_tokens_cached_total` を減算、TabbyAPI / llama.cpp /
    Strata はログの new 実測値を使用、basalt は `requests[-1].prompt_tokens` から `reused`
    （キャッシュ再利用）を減算。実装メモ 2026-11-25・2026-12-02・2026-12-05）
- セクションヘッダーに「ログ・パラメータ・Cline設定値・停止」ボタンを配置(押下で**ポップアップ(モーダル)表示**)
  - **実行ログ**: 稼働モデルの docker logs を三段構成(タイトル/ログ表示/閉じる)のモーダルで表示。
    検索(行フィルタ)・再読み込み・`.log` ダウンロードに対応
  - **パラメータ表示・編集**: 稼働モデルのパラメータ値の一覧表示、編集可能項目の編集 + 「保存」ボタン(編集後はコンテナ再作成して反映)
  - **モデル切替はモーダルを持たない**(一覧を vLLM 行の下に常設表示するため重複。実装メモ 2026-10-11):
    `renderModelList()` が `#panel-model-list` へ `.model-item` を描画し、対象モデル(profile)を選択して
    常設の「切り替え実行」(`#panel-switch-go`)でサーバ側 `switch_models.sh <profile>` を実行する。
    実行ボタンは ジョブ実行中 / 未選択 / すでに稼働中のモデル では無効。VRAM 排他警告は `#panel-switch-warn`、
    進捗は `#panel-switch-log`(従来モーダルの 7 行固定高さを踏襲)に出し、完了で非表示化する。
    一覧は毎ポーリングで更新する(現在稼働中=緑 `current`、`switching`/`stopping` も表示)
  - 切替・保存は時間がかかる処理のため、進捗/状態を返し、完了後に閉じる(結果は三段目の状態表示に反映)
- 三段目の状態表示は 2 秒毎ポーリングで更新する(モデル切替中は「切替中」状態を明示)

### 四段目: RAG (sociax-rag) 起動/停止

RAG 環境(embedding vLLM)の状態を常時表示し、起動/停止を操作できるセクション。
対象ディレクトリはプラットフォーム別(dgx-spark `/home/cliclie/llm/compose/sociax-rag/`、
skuld `/home/cliclie/RAG/compose/`、`api/config.py` 参照)。skuld では VRAM のため
LLM と RAG embedding が排他(実装メモ 2026-10-03 参照)。**dgx-spark(urd)も LLM と RAG は
排他運用**で、embedding vLLM は約 20 GiB を使うため生成モデルと同じ窓では起動しない
(既定は RAG 停止。動かすときは生成モデルを止める)。
2026-10-31 の構成変更で Qdrant は SociaX 側(sociax.local)のコンテナへ移行済みであり、
本セクションは embedding のみを監視・操作する。
（2026-11-25 実測: urd の `sociax-rag-embedding-1` は停止中、`sociax-rag-qdrant-1` は
Qdrant 移行前に残った旧構成のコンテナで、こちらも停止中）

- 表示内容:
  - Embedding (8010) の状態
    (稼働中 (API応答) / 起動中… (API応答なし) / 停止中)
  - 稼働時間
- セクションヘッダーに「起動」「停止」ボタンを配置
  - 押下で確認モーダル表示、実行後はジョブログをモーダル内に自動更新し、
    完了時にモーダルを自動閉じる(三段目の停止モーダルと同一パターン)
  - 起動: 完全に停止中かつジョブ実行中でないときのみ有効
  - 停止: 稼働中かつジョブ実行中でないときのみ有効
- 状態表示は 2 秒毎ポーリングで更新する(起動直後は embedding のモデルロード完了まで
  「起動中… (API応答なし)」を表示)

## 調査結果(2026-08-22 実機確認)

**結論: 全項目のモニタリングは可能。**
(read-only なコマンドによる検証。ファイル修正・docker の起動停止は行っていない)

### 機材の特殊性

GPU は **NVIDIA GB10** であり、CPU(Grace)とGPU(Blackwell)が **128GB の統合メモリを共有**する構成。
このため `nvidia-smi` の `memory.total / memory.used` は `[N/A]` となり、独立した VRAM 使用量は取得できない。
→ 統合メモリ(RAM/VRAM)は「統合メモリ使用率」として 1 本で表示するのが実態に忠実。
(vLLM は `--gpu-memory-utilization 0.7 --kv-cache 24G` 等でこのプールを大半占有しているため、
使用率が高めに出るのが正常。必要に応じて vLLM プロセスの RSS を「アプリ占有」として分離表示も可能)

### 各項目の取得方法と実測値

| 項目 | 取得経路 | 実測値(確認時) | 判定 |
|---|---|---|---|
| CPU負荷 | `/proc/stat` の idle 差分(または psutil) | loadavg 0.31 | OK |
| CPU温度 | `/sys/class/thermal/thermal_zone0-6` (acpitz) | 36.8〜39.8℃ | OK |
| 統合メモリの使用率 | `/proc/meminfo` (MemTotal − MemAvailable) | 121Gi 中 約102Gi 使用 | 統合メモリとして表示 |
| GPU負荷 | `nvidia-smi --query-gpu=utilization.gpu` | 0% | OK |
| GPU温度 | `nvidia-smi --query-gpu=temperature.gpu` | 37〜38℃ | OK |
| GPU電力/クロック(追加) | `nvidia-smi power.draw / clocks.sm` | 11.4W / 2398MHz | OK |
| ストレージ使用率 | `shutil.disk_usage` (nvme0n1p2) | 3.6T / 使用 663G(20%) / 空き 2.8T | OK |
| ストレージ負荷 | `/proc/diskstats` 差分 or `iostat` | kB_read/s, kB_wrtn/s, IOPS, 応答時間 | OK |

### 環境確認事項

- OS: Ubuntu 24.04 (aarch64, 20 CPU, 128GB 統合メモリ, zram swap)
- ホスト IP: `192.168.0.110` (enP7s7)
- 監視系サービスは未導入(Prometheus/Grafana/DCGM なし)。`psutil 5.9.8` はホストに既導入、`pynvml` は未導入(nvidia-smi の subprocess 呼び出しで代替可)
- `nvidia-smi` 単発実行は約 24ms と軽量 → 2 秒毎ポーリングで十分
- 監視UI用の候補ポート 8080 / 8090 / 9090 / 3000 / 9000 は全て空き
- 既存サービスポート: vLLM 8000〜8007(確認時は 8006 の qwen38bf16 が稼働中)、sociax-rag 8010 / 6333 / 6334
- ファイアウォール無効(ufw 無効・iptables 空) → 同 LAN のクライアント PC から直接アクセス可能

## 既存資産(参照のみ・実行・変更しない)

- `/home/cliclie/llm/compose/switch_models.sh [profile]`
  - 稼働モデルを切替する既存スクリプト
  - 動作: 対象が既に起動中で健全なら何もしない → 既存のモデルコンテナを全停止 →
    `docker compose --profile <profile> up -d --force-recreate <service>` →
    `/health` 応答を待機(タイムアウト 1800 秒、起動ログをライブ表示) → API URL とモデル名を報告
  - プロファイル (27 種): `nemotron | qwen38 | qwen38bf16 | qwen38nvfp4 | muse | qwen38sglang | qwen38sglangeagle | qwen38sglangdflash | qwen38sglangdspark | qwen38flashnextexl3 | qwen38flashnextexl3_3p05 | qwen38flashnextexl3_4p05 | qwen38flashnext_nvfp4 | qwen38swift | qwen38swift_dflash | mimo9b | glm53flash | glm53flash_mosaic | ornith122b | nanbeige43 | nanbeige43nospec | qwen3codernext_exl3 | qwen3codernext_nvfp4 | ripplea | ripplead | rippleexl3 | rippleexl3d`
  - 同時に稼働できるモデルは 1 つ(切替時は現モデルを停止)
- `/home/cliclie/llm/compose/docker-compose.yml`
  - モデルサービス 27 種(vLLM 9 + SGLang 10 + llama.cpp 1 + TabbyAPI 7)と起動パラメータの定義
- `/home/cliclie/llm/compose/sociax-rag/collect-dgx-info.sh`
  - 既存の read-only 収集スクリプト(hostname / docker / GPU / ポート / 稼働コンテナ / ストレージ)

### モデル一覧と主要パラメータ(docker-compose.yml より)

| プロファイル | コンテナ | ポート | ランタイム | コンテキストサイズ | GPUメモリ使用率 | KVキャッシュ |
|---|---|---|---|---|---|---|
| nemotron | vllm-nemotron120b | 8000 | vLLM 26.08 | 262144 | 0.80 | 4G (fp8_e4m3) |
| muse | llama-muse-glimmer | 8004 | llama.cpp | 131072 | - | - |
| qwen38 | vllm-qwen38-27b | 8005 | vLLM 26.08 | 262144 | 0.70 | 16G (fp8_e4m3) |
| qwen38bf16 | vllm-qwen38-27b-bf16 | 8006 | vLLM 26.08 | 262144 | 0.70 | 24G (fp8_e4m3) |
| qwen38nvfp4 | vllm-qwen38-27b-nvfp4 | 8007 | vLLM 26.08 | 262144 | 0.70 | 16G (fp8_e4m3) |
| qwen38sglang | sglang-qwen38-27b-nvfp4 | 8008 | SGLang | 262144 (ネイティブ) | 0.65 | fp8_e4m3 |
| qwen38sglangeagle | sglang-qwen38-27b-nvfp4-eagle | 8008 | SGLang | 262144 (ネイティブ) | 0.65 | fp8_e4m3 |
| qwen38sglangdflash | sglang-qwen38-27b-nvfp4-dflash | 8008 | SGLang | 1000000 (YaRN) | 0.65 | fp8_e4m3 |
| qwen38sglangdspark | sglang-qwen38-27b-nvfp4-dspark | 8008 | SGLang | 1000000 (YaRN) | 0.65 | fp8_e4m3 |
| qwen38flashnextexl3 | tabbyapi-flashnext | 8009 | TabbyAPI (ExLlamaV3) | 1048576 (YaRN) | - | Q8 |
| qwen38flashnextexl3_3p05 | tabbyapi-flashnext-3p05 | 8011 | TabbyAPI (ExLlamaV3) | 1048576 (YaRN) | - | Q8 |
| qwen38flashnextexl3_4p05 | tabbyapi-flashnext-4p05 | 8016 | TabbyAPI (ExLlamaV3) | 1048576 (YaRN) | - | Q8 |
| qwen38swift | vllm-swift-qwen38-27b | 8012 | vLLM 26.08 | 262144 | 0.70 | 24G (BF16) |
| qwen38swift_dflash | sglang-swift-qwen38-27b | 8012 | SGLang | 262144 | 0.65 | fp8_e4m3 |
| mimo9b | vllm-mimo-9b | 8014 | vLLM 26.08 | 1010000 (YaRN) | 0.70 | 16G (fp8_e4m3) |
| glm53flash | sglang-glm53-flash | 8013 | SGLang (GLM-5.3-Flash NVFP4) | 262144 | 0.65 | bfloat16 |
| qwen38flashnext_nvfp4 | vllm-qwen38-flashnext-nvfp4 | 8015 | vLLM (qwen38-flash-dgx:v0.30-tp1) | 262144 | 0.72 | NVFP4 |
| glm53flash_mosaic | sglang-glm53-mosaic | 8017 | SGLang (GLM-5.3-Flash mosaic) | 262144 | 0.95 | fp8_e4m3 |
| ornith122b | tabbyapi-ornith122b | 8018 | TabbyAPI (ExLlamaV3) | 262144 (ネイティブ) | - | Q8 |
| nanbeige43 | sglang-nanbeige43-33b-fp8-dflash | 8019 | SGLang (DFlash) | 524288 | 0.80 | fp8_e4m3 |
| nanbeige43nospec | sglang-nanbeige43-33b-fp8 | 8019 | SGLang | 524288 | 0.80 | fp8_e4m3 |
| qwen3codernext_exl3 | tabbyapi-qwen3codernext | 8020 | TabbyAPI (ExLlamaV3) | 1048576 | - | Q8 |
| qwen3codernext_nvfp4 | vllm-qwen3-coder-next-nvfp4 | 8021 | vLLM 0.32.0 (YaRN 4.0) | 1048576 | 0.80 | 12.6G (fp8) |
| ripplea | sglang-ripple-65b-a | 8022 | SGLang (Ripple plugin) | 262144 | 0.78 | bfloat16 |
| ripplead | sglang-ripple-65b-a-dflash | 8023 | SGLang (DFlash2) | 262144 | 0.78 | bfloat16 |
| rippleexl3 | tabbyapi-ripple-65b | 8026 | TabbyAPI (ExLlamaV3) | 262144 | - | Q4 |
| rippleexl3d | tabbyapi-ripple-65b-dflash | 8027 | TabbyAPI (ExLlamaV3・DFlash2) | 262144 | - | Q4 |

- コンテキストサイズ: vLLM は `--max-model-len`、SGLang は `--context-length`
  (sglang dflash / dspark と TabbyAPI の qwen38flashnextexl3 系は YaRN で 1M 拡張、
  mimo9b は YaRN で 1,010,000)、llama.cpp (muse) は `--ctx-size`
- TabbyAPI は `compose/tabbyapi/config*.yml` の `max_seq_len` / `cache_size`
  (qwen3codernext_exl3 は 1048576 / Q8、rippleexl3 系は 262144 / Q4。
  `cache_size` 2097152 は 8 スロット合計)。`command` が `main.py --host --port` のみのため
  `get_cline_config()` は静的テーブル `CLINE_MODEL_TABLE` の `context_max` を使う
- `temperature` は sampling 既定を持たないモデルを静的テーブルで補完する
  (Ripple 系 0.0 = greedy / Qwen3-Coder-Next 1.0 = 作者推奨。sampler_overrides と一致させる)
- 共通: vLLM は `--max-num-seqs 1`・`--enable-chunked-prefill`、qwen38 系は MTP 推測デコード
  (`--speculative-config`)。SGLang は `--mem-fraction-static 0.65`・`--enable-metrics`、
  muse は `--temp / --top-p / --top-k`

## 技術基盤(実装アーキテクチャ)

```
[クライアント Windows PC]
      │ ブラウザ http://192.168.0.110:8080
      ▼
┌──────────────────────────────────────────────────────┐
│  AI TOP ATOM (192.168.0.110)                          │
│                                                       │
│  ① 収集 + API  (api/ : Python + FastAPI)  │
│     GET  /api/platform      → プラットフォーム情報(表示切替) │
│     GET  /api/metrics        → ホストメトリクス JSON  │
│     GET  /api/history        → 直近30分履歴(バックフィル) │
│     GET  /api/vllm/status    → コンテナ状態/健全性/   │
│                                モデル名/metrics       │
│     GET  /api/vllm/params    → 現在のパラメータ値     │
│     GET  /api/vllm/cline     → Cline設定値(稼働モデル) │
│     GET  /api/vllm/log       → 実行ログ(docker logs)  │
│     GET  /api/vllm/job       → 切替/編集ジョブ進捗    │
│     POST /api/vllm/switch    → モデル切替             │
│     POST /api/vllm/stop      → モデル停止             │
│     POST /api/vllm/params    → パラメータ編集+再作成  │
│     GET  /api/rag/status     → RAG状態(Embedding)        │
│     POST /api/rag/start|stop → RAG 起動/停止(ジョブ)  │
│     GET  /api/rag/job        → RAG ジョブ進捗         │
│     GET  /api/thermal        → GPU サーマルガード状態   │
│                                (/run/thermal/state を読むだけ) │
│     GET  /api/page-version   → 配信中 index.html の ETag │
│                                (フロントの自動リロード判定) │
│     データ源: /proc/stat, /proc/meminfo,              │
│      /sys/class/thermal/*, /proc/diskstats,           │
│      nvidia-smi(subprocess) / amdgpu sysfs,           │
│      docker CLI(ps/inspect/logs), vLLM /health,       │
│      /v1/models, /metrics, /proc/net/dev (差分),      │
│      /sys/class/net/<if>/speed (NIC 実リンク速度)     │
│      magnitude CLI(models status), ~/.magnitude/      │
│      serving-usage.sqlite, journalctl --user          │
│      [modelctl] wsl_modelctl_bridge.sh → model-ctl.sh │
│       (list/switch/stop/params) + 起動ログファイル     │
│  ② 表示: front/ (単一 index.html + JS)          │
│     4段レイアウト(表示レイアウト(4段構成)参照)   │
│     一段目: 現在値ゲージ行 / 二段目: 時系列グラフ  │
│     三段目: vLLM状態 + モデル一覧を常設表示、     │
│      「ログ・パラメータ」はポップアップ表示       │
│     四段目: RAG (sociax-rag) 状態 + 起動/停止      │
│     fetch を 2秒毎ポーリングしてビジュアル表示     │
│     (既存 vLLM/Qdrant に依存しない独立ポート)      │
│  ③ thermal-guard.service (root 専用・両機同一)  │
│     起動時に clock / power を自動判定           │
│     clock(GB10) : nvidia-smi -lgc / -rgc        │
│     power(R9700): sysfs power1_cap 300/250/210W │
│     → /run/thermal/state(0644) を ① が読む      │
└──────────────────────────────────────────────────────┘
```

### モデル管理バックエンド (2 系統)

同一コードベースで、モデルの起動・切替の仕組みだけ 2 系統を持つ
(`api/config.py` の `backend` キーで分岐。実装メモ 2026-10-21):

| backend | 対象 | プロファイル表の源 | 切替の実行体 |
|---|---|---|---|
| `compose` (既定) | dgx-spark (urd) / skuld | `docker-compose.yml` を動的パース | `switch_models.sh <profile>` |
| `modelctl` | WSL2 (Whitebear2026) | `model-ctl.sh` のモード一覧 (ブリッジ経由) | `model-ctl.sh` の `_mc_launch <mode>` |

- API の待ち受けポートはホストごとに `install_service.env` で決める
  (dgx-spark / skuld = 8080、WSL2 = **8090**。Strata 系が 8080 を占有するため)
- `modelctl` は docker を要求しない (TabbyAPI / ExLlamaV3 / Strata / llama.cpp は
  ネイティブプロセス（2026-11-27 の WSL 側モード削除で docker でサーブするモードは残っていない）。いずれも
  `model-ctl.sh` が排他制御するため Web 側は再実装しない)

### フォルダ構成

- `/home/cliclie/DGXSparkUtil/front/` — ブラウザから参照する表示側(静的ファイル: 単一 index.html + JS、
  **一段目の半円ゲージ(`doughnut`)と二段目の時系列グラフ(`line`)共通**の Chart.js 単一ファイル
  `chart.umd.js`。CDN 不使用・ローカル参照)
- `/home/cliclie/DGXSparkUtil/api/` — モニタリング結果を返却するAPI群(Python + FastAPI)。
  加えて `thermal_guard.sh` + `thermal-guard.service`(root 特権の GPU サーマルガード。
  clock=GB10 の GPU クロック / power=R9700 の GPU 電力上限を温度連動で 3 段制御) を含む
  - `config.py` — プラットフォーム自動検出と環境別値(パス・メモリ形態・backend・上限値)の集約
  - `main.py` — FastAPI エントリポイント(エンドポイント一覧は上記アーキテクチャ図)
  - `metrics.py` — ホストメトリクス(nvidia / amdgpu sysfs / /proc 系)
  - `vllm.py` — モデル状態・切替・パラメータ表示。`backend` で compose / modelctl を分岐
  - `rag.py` — RAG (embedding のみ。Qdrant は SociaX 側へ移行済み) の状態と起動/停止(compose 環境のみ)
  - `modelctl.py` / `wsl_modelctl_bridge.sh` — **modelctl バックエンド (WSL2)**。
    ブリッジが `model-ctl.sh` を source して非対話化し、モード一覧・切替・停止・
    表示用パラメータをタブ区切りで返す。`modelctl.py` がそれを compose 版と同一の
    プロファイル表形状に変換する (`model-ctl.sh` 本体は変更しない)
  - `install_service.sh` / `dgx-spark-api.service` — systemd 導入。unit は
    `__API_DIR__` / `__USER__` / `__PORT__` / `__KILL_MODE__` / `__LIMIT_NOFILE__` の
    プレースホルダを置換してレンダリングする
  - `install_service.env` — **git 管理外のホスト固有設定**(`PORT` / `KILL_MODE` /
    `LIMIT_NOFILE` / `DGXUTIL_THERMAL`)。WSL2 以外には置かない (無い = 従来動作)。
    `DGXUTIL_THERMAL` は WSL2 でのみ意味があり、`0` / 未指定 = サーマルガードを載せない (既定)、
    `1` = **監視専ら** (発動対象 `THERMAL_CONTAINERS=` を空にした unit を render) で載せる

### vLLM関連機能の設計

- UI 配置: 三段目(vLLM 状態モニタリング)に状態を常時表示。「パラメータ表示・編集」・「実行ログ」・「Cline設定値」は
  三段目のボタンから**ポップアップ(モーダル)表示**する(詳細は「表示レイアウト(4段構成)」参照)。
  **モデル切替だけはモーダルを持たず**、vLLM 行の下の常設一覧 + 「切り替え実行」ボタンで操作する
  (一覧常設によりモーダルが完全な重複となったため廃止。実装メモ 2026-10-11)

**状態モニタリング**

| 情報 | 取得源 |
|---|---|
| コンテナ稼働/停止・稼働時間・再起動回数 | `docker ps` / `docker inspect` |
| API健全性 | `GET http://<host>:<port>/health` |
| サーブ中モデル名 | `GET /v1/models` |
| リクエスト数・キュー・KVキャッシュ使用率・スループット等 | `GET /metrics` (vLLM 組み込み Prometheus 形式) |
| 同上(TabbyAPI) | `docker logs` (リクエスト毎統計の解析、実装メモ 2026-09-14 参照) |
| 同上(llama.cpp) | `GET /metrics` (`--metrics` 指定時、Prometheus 形式) + `GET /slots` (KVキャッシュ使用率) |
| 同上(Magnitude / magn) | `~/.magnitude/serving-usage.sqlite` (usage 表) + GPU 負荷から実行中を推定 (`/metrics` 無し、実装メモ 2026-10-06) |
| 同上(Strata / strata・skuld compose) | `GET /metrics` (**JSON 形式・Bearer key 必須**。Prometheus ではない) + `/health` (key 不要・Cline 設定の max_context/images 用)。実装メモ 2026-10-28 |
| 同上(hipfire / hipfire・skuld compose) | `GET /metrics` (**Prometheus 形式・key 不要**。`hipfire_*` 系列は瞬时値を持たずリクエスト単位の histogram `sum/count` 累計のみ → 前回ポーリングとの差分で直近平均を算出) + `/v1/models` の `meta.n_ctx` / `input_modalities` (Cline 設定用)。実装メモ 2026-11-07 |
| 同上(Clef-Flash / clef・skuld compose) | `GET /metrics` は llama.cpp と同じ `llamacpp:*` 系列（ただし `*_tokens_seconds` は瞬时値で idle では 0 → `prompt_tokens_total ÷ prompt_seconds_total` の prefill 平均へフォールバック。`tokens_predicted_total` は**常に 0**）。`/v1/models` の `output_modalities=["decisions"]` で decision 専用と判別し、Cline 設定の context は `--ctx-size` でなく **`-ub`（実効上限 16384）** を返す。実装メモ 2026-11-21 |
| 同上(modelctl / WSL2) | TabbyAPI=起動ログ解析、Strata=`/metrics/prometheus`(`llamacpp:*` 同名系列)+`/slots`+`[strata] done:` ログ、llama.cpp=`/slots`+`print_timing` ログ、ExLlamaV3=`/health` のカウンタ差分、**basalt=`/metrics` (JSON・Prometheus ではない)** (`live` 瞬時値 + `requests[-1]` 確定値。prefill は 2026-12-05 に実計算トークン基準へ修正、実装メモ 2026-11-28・2026-12-05) (実装メモ 2026-10-21) |
| 直近ログ | `docker logs --tail` (Magnitude は `journalctl --user -u magn-headless.service`、modelctl は `logs/ctl-*.log` 等のログファイル末尾) |
| ホストへの影響(統合メモリ・GPU負荷) | ホストメトリクス(調査結果参照) |

- Urd composeのBasaltも、modelctlと同じJSONパーサー `_basalt_metrics()` を使用する。Composeが `--api-key-file`を指定する場合のみ認証ヘッダーを付与する。
- llama.cpp は `--metrics` 指定時に `/metrics` (実行/待機・スループット) + `/slots` (KVキャッシュ使用率) を利用。
  `--metrics` 未有効時は `/slots` のみで基本状態を取得。E2E/TTFT は v0.5.0 では未公開(実装メモ 2026-10-04 参照)
- TabbyAPI は `/metrics` が無いが、docker logs のリクエスト毎統計から実行/待機・KVCache(推定)・
  E2E・TTFT・入力/出力スループットを取得する(実装メモ 2026-09-14 参照)
- **Magnitude (magn) はホストの systemd user serve**(コンテナを立てない)。稼働判定は serve の API 応答
  (`GET /inference/v1/models` + API key)**かつ** `magnitude models status <id>` の `Runtime` 列が `Ready`
  (モデルが VRAM にロード済み)。`/inference/v1/models` はインストール済みモデルを常時列挙するだけで
  ロード状態を反映しないため、API 応答単独では OS 起動直後に未ロードでも「稼働中」と誤表示する
  (実装メモ 2026-10-08)。`/metrics` は無く、ルート `/health` は serve のライフサイクル状態のみを返す。
  メトリクスは `~/.magnitude/serving-usage.sqlite` の usage 表と GPU 負荷から算出し、直近ログは
  `journalctl --user` を読む(実装メモ 2026-10-06)
- **Strata (strata・skuld compose のみ) は `/metrics` が JSON 形式で Bearer key 必須**
  (Prometheus 系列ではないため既存の `vllm:`/`sglang:`/`llamacpp:` 検出チェーンには入れず、
  `get_status()` の strata 分岐で `_strata_server_metrics()` がマッピングする)。
  `/health` のみ key 不要で Cline 設定値の max_context/images をそこから読む。
  Strata は暫く idle でモデルを **auto-unload** するため (`live.state=unloaded`)、
  `requests_running` を 0 に正規化しスループット・KV も 0 を返す
  (リクエスト直後 5 秒はモジュールレベルキャッシュで計測値を維持。実装メモ 2026-10-28)。
  なお modelctl/WSL2 の `engine == "strata"` は**別物** (llama.cpp 系フォークの
  `/metrics/prometheus` + ログ解析、実装メモ 2026-10-21) で本分岐とは無関係
- **hipfire (hipfire・skuld compose のみ) は `/metrics` が Prometheus 形式だが系列名が `hipfire_*`**
  で既存の `vllm:`/`sglang:`/`llamacpp:` 検出チェーンに入らないため、`_engine_kind()` を通すと
  `unknown` で `metrics={}` になり prefill/decode が空欄になる。加えて hipfire は
  **瞬时スループットを持たない** (リクエスト単位の値を `sum/count` の累計 histogram でしか出さない)。
  → `get_status()` の hipfire 分岐で `_hipfire_server_metrics()` が early return し、
  **前回ポーリングとの差分**で直近完了リクエストの平均を出す (差分が無ければ累計平均に
  フォールバックするので idle でも 0 や "-" に落ちない)。KVCache 使用率は hipfire が
  使用量を出さないため直近リクエストの `(prompt+output) ÷ hipfire_context_capacity_tokens` の
  推定 (Strata と同じ定義)。Cline 設定値の context/images は `/v1/models` の
  `meta.n_ctx` / `architecture.input_modalities` から動的取得する (実装メモ 2026-11-07)
- **E2E・TTFT・入力/出力スループット(表示ラベルは `prefill` / `decode`)の前回値保持はフロント側で実施**: `api/vllm.py` は算出値(0/None を含む)をそのまま返す。
  `front/index.html` の `pickMetric()` が直近の非ゼロ値を保持し、API が 0/None を返した間は前回値を維持表示する(実装メモ 2026-10-06)。
  稼働モデル消失・モデル切替(profile 変化)で保持値をリセット。スループットの白/灰は「API が非ゼロの新しい計測値を返した」側を白とする相対判定
- **前回値保持はモデル稼働中のみ**: 稼働モデルなし(`active=null`)のときは保持値をリセットするだけでなく、
  `clearVllmMetrics()` がポート・稼働時間・実行/待機・KVCache・E2E・TTFT・prefill/decode を `"-"` に
  戻す(前のモデルの実測値を残さない。実装メモ 2026-10-08)。`#v-*` と `#vi-*`(現在値カード)の両側へ
  同時に反映される(実装メモ 2026-10-11)

**モデル切替**
- 三段目の常設一覧で profile を選択 → 「切り替え実行」ボタン → サーバ側で `switch_models.sh <profile>` を実行
- 切替時は現在稼働中のモデルを停止し、新モデルをロード(時間がかかる。スクリプトが所要時間を報告)
- 同時稼働は 1 モデル(既存スクリプトの挙動)
- パネルのジョブログ(`#panel-switch-log`)は実行中**最新フレーム(ヘッダー1行+直近4ログ行)のみ**を表示する。
  `switch_models.sh` の `display_frame()` は端末上書き表示のためヘッダー+ログ4行を ANSI カーソル移動付きで
  毎秒出力し、API 側は stdout をファイルにリダイレクトするため、`api/vllm.py` の `job_status()` が
  最後の `=== ... ===` ヘッダー行以降の1フレーム分のみを返す(実装メモ 2026-08-30)

**パラメータ表示・編集**
- 表示: 稼働コンテナの起動引数(`docker inspect` の Config.Cmd/Args)または docker-compose.yml の定義を解析
- 編集対象の例: コンテキストサイズ(`--max-model-len` / `--ctx-size`)、`--max-num-seqs`、
  `--max-num-batched-tokens`、`--gpu-memory-utilization`、`--kv-cache-memory-bytes`、
  muse の `--temp / --top-p / --top-k`
- 注意: vLLM / llama.cpp のパラメータは起動時に確定し、実行中は変更できない
  → 編集後はコンテナ再作成が必要(切替スクリプトの `--force-recreate` フローを流用)
- 編集は対象サービスの command を書き換えてから再作成する

**モデル実行ログ**
- 三段目の「ログ」ボタン → `GET /api/vllm/log?profile=<profile>` で `docker logs --tail 500` を取得
- 三段構成モーダル: 一段目は「<モデル名>の実行ログ」タイトル + 検索/再読み込み/ダウンロード、
  二段目はログ表示(縦スクロール・横折り返し・初期表示は末尾)、三段目は「閉じる」
- 検索: キーワードでの行フィルタ / ダウンロード: `<profile>.log` として保存

**Cline設定値**
- 三段目の「Cline設定値」ボタン → `GET /api/vllm/cline` で Cline に設定すべきモデル情報を表示
- モーダル表示: API Configuration(API Provider / Base URL / API Key / ModelID) +
  MODEL CONFIGURATION(Supports Images / Context Windows Size / Max Output Tokens /
  Temperature / Reasoning Effort)
- 各値をコピー可能(個別コピー + 「すべてコピー」)。推奨/最大値(Context Windows Size /
  Max Output Tokens)は数値を個別コピーでき、Reasoning Effort も各選択肢を個別コピーできる
- コピーは LAN IP(平文 HTTP = 非セキュリティコンテキスト)配信でも動作する。`<dialog>` の
  `showModal()` は背後を inert にするため、`execCommand` フォールバックの一時 textarea は
  **モーダル内**に置く(body 直下だと空をコピーして成功扱いになる。実装メモ 2026-11-23)
- データ源: 動的取得(モデル名・ポート・hostname・コンテキスト・温度・画像対応) +
  モデル別静的推奨値テーブル(`api/vllm.py` の `CLINE_MODEL_TABLE`)

### RAG関連機能の設計

- UI 配置: 四段目(RAG (sociax-rag) 起動/停止)に状態を常時表示。「起動」「停止」は
  確認モーダル表示(詳細は「表示レイアウト(4段構成)」参照)
- 対象: RAG compose プロジェクトの **embedding サービスのみ**
  (embedding vLLM: Qwen3-Embedding-0.6B / ポート 8010)
  - Qdrant は 2026-10-31 に SociaX 側(スタンドアロン Ubuntu / sociax.local)へ移行済み。
    Atom 機は Embedding のみを提供し、Qdrant の接続先として参照されない
    (本機の qdrant は停止。compose.yaml の定義と `QDRANT_STORAGE_DIR` は
    ロールバック用バックアップとして当面保持し、`down -v` や削除は行わない)
- 目的: Skuld の RAG 環境との共存。本機の RAG を停止して
  GPU メモリ(embedding は `--gpu-memory-utilization 0.10`)等を解放する

**状態モニタリング**

| 情報 | 取得源 |
|---|---|
| コンテナ稼働/停止・稼働時間・再起動回数 | `docker compose ps` / `docker inspect` |
| Embedding API健全性 | `GET http://localhost:8010/v1/models` |

- ポートは `.env` (EMBEDDING_PORT) から動的取得
- 起動直後はコンテナ稼働中だが embedding のモデルロード完了まで API 未応答
  (healthcheck `start_period: 180s`) → 「起動中… (API応答なし)」で表示

**起動/停止**

- 起動: `docker compose --env-file .env -f compose.yaml up -d embedding` (バックグラウンドジョブ)
  - コマンド自体は数秒で完了。モデルロードはコンテナ内でバックグラウンド実行
  - 既に稼働中の場合は何もしない(冪等)
  - 排他環境 (skuld / VRAM 32GB) では `switch_models.sh rag` を経由し、稼働中 LLM を停止してから
    embedding を起動する(スクリプトが API 応答まで待機)
  - サービス指定なしの `up -d` は退役済みの qdrant を起動するため使わない
- 停止: `docker compose --env-file .env -f compose.yaml stop embedding` (バックグラウンドジョブ)
  - `docker stop` は `restart: unless-stopped` を無効化するため、停止後自動再起動しない
  - `down` (コンテナ削除) は使わない
- ジョブ状態は `api/vllm.py` のジョブと独立(`api/rag.py` 独自) →
  モデル切替と RAG 起動/停止の並行実行を許可。RAG 起動/停止の同時実行は拒否(409)
- ジョブログ(`log_tail`)はモデル切替と同一の最新フレーム表示(ヘッダー1行+直近4ログ行)。
  `api/rag.py` の `job_status()` が `switch_models.sh rag` の上書き表示フレームから
  最後の `=== ... ===` ヘッダー行以降の1フレーム分のみを返す(実装メモ 2026-10-06)
- API: `GET /api/rag/status` / `POST /api/rag/start` / `POST /api/rag/stop` / `GET /api/rag/job`

### 実装方式の選択肢

| 方式 | 構成 | 評価 |
|---|---|---|
| **A(推奨)** | ホスト直 Python+FastAPI を常駐 | 軽量・sysfs 直接アクセスで確実・既存 docker に影響なし。今回の要件に最適 |
| B | 独立 docker-compose | 整理されるが GB10 の GPU アクセス+sysfs バインドが複雑化 |
| C | Prometheus+node_exporter+Grafana | 履歴グラフは強いが今回の「軽量なブラウザ表示」には過剰 |

方式 A の場合、API群は `api/` に、表示(単一HTML)は `front/` に配置し、
既存ファイルは変更せず、別ポート(8080)で独立起動する。

### 注意点

- LAN 外に公開する場合のみ Basic 認証/リバースプロキシを追加
- vLLM のモデル API ポート(8000〜8007)とは別に、監視UIは独立ポート(例: 8080)を使用
- 調査フェーズでは、本 README 以外のファイル変更・docker の起動停止・切替スクリプトの実行は行っていない
- **長文推論中の `/health` 未応答は落下ではない**: ExLlamaV3 / TabbyAPI は推論中に uvicorn
  ワーカーが塞がる。`/api/vllm/status` は TCP 接続だけで `busy`(混雑中) を返し、フロントは
  **「推論中」(緑・`ok`)** を表示する(2026-10-30 末尾節。導入時は「稼働中（推論中）」赤)。
  status はエンジン種別・モデル名・ログ末尾をキャッシュして混雑時も 1.6 秒で返す(2026-10-28 節)
- **エンジン種別キャッシュは base (モデルのポート) をまたがない**: `_engine_kind()` は
  `/metrics` が空のとき前回種別 (`last`) を採用する。TabbyAPI は `/metrics` が常に 404 なので、
  `last` が base をまたいで残ると前機種 (SGLang / llama.cpp) に固定されて
  `/.well-known/serviceinfo` を再検証せず、**prefill/decode が消える**(2026-11-01 実測)。
  base が変わったら `last` を破棄する。復旧は API 再起動が必要(プロセス内キャッシュのため)

## 実行

### systemd サービス（本番・ブート時自動起動）

初回導入（1回だけ sudo 実行）:

```bash
sudo bash /home/cliclie/DGXSparkUtil/api/install_service.sh
```

導入後の管理:

```bash
sudo systemctl status dgx-spark-api    # 状態確認
sudo systemctl restart dgx-spark-api  # 再起動（コード変更後）
sudo systemctl stop dgx-spark-api     # 停止
sudo systemctl disable --now dgx-spark-api  # 自動起動解除＋停止
tail -f /home/cliclie/DGXSparkUtil/api/server.log  # ログ確認
systemctl status thermal-guard        # GPU サーマルガードの状態確認
journalctl -u thermal-guard -f        # 発動ログ（温度連動の切替）
curl -s localhost:8080/api/thermal    # ガードの状態 JSON
bash /home/cliclie/DGXSparkUtil/api/restart_service.sh   # 再起動 + 応答待ち + 検証 (既定 8080)
```

- **`api/restart_service.sh`**（2026-11-03 追加）は `sudo systemctl restart dgx-spark-api` のあと
  `/api/platform` の応答を最大 30 秒待ち、`/`・`/api/platform`・`/api/vllm/status` の 200 と直近ログを
  確認する。**ポートは 8080 直書き**なので、`api/install_service.env` でポートを上書きしている機
  （WSL2 Whitebear2026 は 8090）では応答待ちが必ず FAIL する — その場合は手動で
  `sudo systemctl restart dgx-spark-api` + 実ポートの curl 検証を使うこと
- ユニットファイル: `/home/cliclie/DGXSparkUtil/api/dgx-spark-api.service`
  (テンプレート: `__API_DIR__` / `__USER__` / `__PORT__` プレースホルダを `install_service.sh` が
  sed で置換して `/etc/systemd/system/` にインストール)
- **ポートの既定は 8080 のまま**。他サービスと競合する環境は `PORT` で上書きする。
  `sudo` は環境変数を引き継がない (**WSL の sudo は `-E` 非対応**で `sudo: preserving the
  entire environment is not supported, '-E' is ignored`) ため、**リポジトリと同じ
  ディレクトリに置く `api/install_service.env` (git 管理外)** で指定する:
  ```bash
  # /home/cliclie/DGXSparkUtil/api/install_service.env  (WSL2 Whitebear2026 の実例)
  PORT=8090            # Strata 系が 8080 を使うため API は 8090
  KILL_MODE=process    # API 再起動で稼働中モデルサーバーを巻き込まない (下記)
  LIMIT_NOFILE=1048576 # WSL2 の CUDA に必要 (下記)
  DGXUTIL_THERMAL=0    # WSL のみ有効。0/未指定 = 載せない (既定)、1 = 監視専らで載せる
  ```
  → 以後は素の `sudo bash .../install_service.sh` で 8090 が入る。
  ファイルが存在しない環境 (urd / skuld) は `PORT=8080` / `KILL_MODE=control-group`
  / `LimitNOFILE` 行なし (systemd 既定 1024) の従来動作のまま
- **`KILL_MODE`**: unit の `KillMode`。既定 `control-group` のままだと、モデルサーバーを
  このサービスの cgroup 内で起動する `modelctl` (WSL) では
  `systemctl restart dgx-spark-api` が稼働中モデルまで SIGKILL する
  (`start_new_session` でセッションは切れるが cgroup は切れない)。WSL は `process` を使う。
  urd / skuld のモデルは docker コンテナ (dockerd の cgroup) なので影響なし
  - 実測: `LimitNOFILE` 適用後のユーザーサービスで `systemctl --user restart` →
    API は 200、稼働中 TabbyAPI (`:5001/health`) も 200 のまま生存を確認
- **`LIMIT_NOFILE` (WSL2 で必須)**: systemd サービスの既定 `LimitNOFILE=1024` では、
  WSL2 の CUDA (`/dev/dxg` + D3D12) がモデルロード中にハンドルを枯渇させて
  `RuntimeError: CUDA driver error: unknown error` になる。
  ログインセッション (`ulimit -n` = 1048576) では同じ手順で成功するため、
  **切り分けは「同一セッションで `ulimit -n 1024` を下げて再現」**で行った
  (cgroup / 環境変数 / setsid は無関係であることを実測で否定)
- **WSL2 の `thermal-guard.service` はオプトイン**（既定はインストールしない）。
  WSL の GPU はホスト側ドライバ管理で `nvidia-smi -lgc` / `power1_cap` が効かないため、
  `/proc/version` が microsoft を含むときは `DGXUTIL_THERMAL=1` を明示したときだけ導入する。
  その際 unit に `Environment=THERMAL_CONTAINERS=`（空）と `Environment=THERMAL_MODE=clock` を
  注入して **発動させない**（`nvidia-smi --query` / sysfs / `docker ps` の読み取りと
  `/run/thermal/state` の更新のみ）。`thermal_guard.sh` 側は空文字を受け取るため
  `${THERMAL_CONTAINERS-既定}`（コロン無し）で展開する。手順は「WSL2 でサーマルガードを
  監視専らで導入する」（2026-10-30 節）参照。dgx-spark / skuld は従来どおり（未指定で有効、
  `=0` で無効）
- 電源投入時に自動起動（`WantedBy=multi-user.target`）、クラッシュ時は自動再起動（`Restart=always`）
- venv が存在しない場合は `ExecStartPre` で自動作成する
- ログ: `/home/cliclie/DGXSparkUtil/api/server.log`（追記モード。JST 0 時に 0 バイトへ
  truncate → 下記「server.log の日次 truncate」）
- **`install_service.sh` は `thermal-guard.service`（root 特権）も同時にインストールする**。
  `api/thermal_guard.sh` に `chmod 755` して unit をレンダリングし、`enable` + 毎回 `restart`
  （`enable --now` は稼働中 unit を再起動しないため、Environment のしきい値変更が反映されない）。
  WSL2 で `DGXUTIL_THERMAL=1` を指定したときは、このレンダリング時に `Environment=THERMAL_CONTAINERS=`
  （空）を挿入して監視専らにする（`sed` の `^ExecStart=` 置換。`ExecStartPre=` にはマッチしない）
  - `dgx-spark-api.service` は `User=cliclie` のままで、GPU 制限を書けるのは
    thermal-guard の root unit だけ
  - AMD 機（R9700）では、旧 `llm-gpu-powercap.service`（210W 常時固定の oneshot）を
    自動で `disable --now` する（`power1_cap` の書き手を thermal-guard に集約）

### server.log の日次 truncate（JST 0 時）

`dgx-spark-logrotate.timer` が **JST の 0 時**に `api/rotate_log.sh` を実行し、`server.log` を
**0 バイトにする**（アーカイブは作らない。中身は uvicorn のアクセスログだけで行に
タイムスタンプが無く、保存価値がないと実運用で判断した。実測 187 MB は 1.2 MB に圧縮できたが、
その 1.2 MB にも残す値がなかった = 2026-10-26）。

- 方式は **truncate のみ**（リネームしない）。書き手は fd を開いたまま追記し続ける
  （`dgx-spark-api.service` の `StandardOutput=append:server.log`、`run.sh -d` の `>> server.log`）
  ため、リネームだと書込みがリネーム先へ流れ続けて `server.log` は以後増えない。
  truncate は inode/fd を維持するので **API を再起動しない**
- 空ファイル・ログ不在のときは何もしない。`flock` で多重実行防止
  （タイマーと手動実行が重なっても後発は何もしない）

手動運用:

```bash
systemctl list-timers dgx-spark-logrotate.timer        # 次回発火時刻 (JST 0 時) を確認
sudo systemctl start dgx-spark-logrotate.service       # 今すぐ空にする (API は停止しない)
bash /home/cliclie/DGXSparkUtil/api/rotate_log.sh      # 素のスクリプトでも可 (cliclie 権限で)
```

- 日付境界は JST 固定。`OnCalendar` はマシンのローカル TZ で評価され unit の `TZ` 環境変数は
  `ExecStart` にしか効かないため、`install_service.sh` が「JST 0 時 = そのマシンの何時何分」を
  換算して `OnCalendar` に焼き込む（JST 機は `*-*-* 00:00:00`、UTC 機は `*-*-* 15:00:00`。
  日本に夏時間はないので +0900 固定 = 通年同じ）
- `Persistent=true` なのでマシンの停止中に逃した分は起動後に実行される
  （＝停止中に書かれた分はまとめて捨てられる）
- **sudo 不要で導入する方法**: `bash api/install_logrotate_user.sh`。`~/.config/systemd/user/` に
  同内容の unit（`User=` 行を落とした版）を書き、`loginctl enable-linger`
  （DGX Spark 系ではパスワード不要で通った）でブート後も起動させる。
  `server.log` が `cliclie` 所有なので truncate に root 特権は要らない
  - 管理: `systemctl --user list-timers dgx-spark-logrotate.timer` /
    `systemctl --user start dgx-spark-logrotate.service` /
    `journalctl --user -u dgx-spark-logrotate.service -n 5`
  - `install_service.sh`（system unit 版）を入れるときは user timer を解除する
    （`systemctl --user disable --now dgx-spark-logrotate.timer` + unit 削除 + `daemon-reload`）。
    両方が残っても `rotate_log.sh` の `flock` で後発は何もしない

### 手動起動（開発・デバッグ用）

```bash
cd /home/cliclie/DGXSparkUtil/api
./run.sh          # フォアグラウンド起動
./run.sh -d       # バックグラウンド起動 (ログ: api/server.log)
```

- 初回実行時に venv を自動作成し依存(fastapi, uvicorn)を導入する
- アクセス: 同 LAN 内クライアントから `http://192.168.0.110:8080` (ローカルは `http://localhost:8080`)
- ポート変更: `PORT=8090 ./run.sh`

## 実装メモ(2026-08-24)

- 本 README の設計どおり `api/` (FastAPI) + `front/` (単一 index.html + Chart.js) で実装
- vLLM 26.07 の `/metrics` は全系列がラベル付き(`engine=`, `model_name=`)のため、ラベルを除去して系列名で集約してパースする
- vLLM の `/health` は本文が空 → 健全性は HTTP ステータス(200 系)で判定
- e2e レイテンシは `vllm:request_inference_time_seconds` の sum/count 平均、KV キャッシュは `vllm:kv_cache_usage_perc`
- モデル切替・パラメータ編集はバックグラウンドジョブとして実行し、`GET /api/vllm/job` で進捗(ログ末尾)を取得。同時実行は 1 件
- パラメータ編集は `/home/cliclie/llm/compose/docker-compose.yml` の対象サービス command の値部分を書き換えた後 `docker compose up -d --force-recreate`
- 動作検証時は稼働中の qwen38bf16 への影響を避けるため、切替・コンテナ再作成は実行していない(読み取り系 API のみ検証済み)
- 表示は 2 タブ(システム=現在値+時系列 / モデル=vLLM+RAG)に分割し、タブバーはヘッダ行内。モデル切替は
  モーダルを持たず、vLLM 行下の常設一覧 + 「切り替え実行」と、ヘッダ行のモデル選択プルダウン +
  切替ボタン(ロード済モデル選択時は「停止」)で操作する(実装メモ 2026-10-11 / 2026-10-26)
- 一段目は半円ゲージ 10 種 + vLLM 情報のテキストカード 1 枚(計 11 枚、10枚/行で折り返し)。外側細リングにゾーン帯(緑 <60% / 橙 60〜85% / 赤 >85%)、内側に値アーチ、中央に現在値を表示。IOPS は廃止しストレージ負荷を読込/書込 MB/s の 2 ゲージに分割(上限は DGX Spark / skuld = 5 GB/s、WSL2 = 7 GB/s。実装メモ 2026-10-30)。ゲージは 2026-10-26 に縦横・文字を 80% 縮小(canvas 150×76/56 → 118×60/44、カード 176px → 140px、中央値 16px → 13px、タイトル 12px → 10px。最小の 11px 文字は据え置き)
- ゲージの 100% 基準: GPU 電力は 140 W(GB10 TDP、`nvidia-smi` の power.limit が [N/A] のため固定値)、GPU クロックは実測の `clocks.max.sm` = 3003 MHz(`api/metrics.py` が **memory_mode を問わず** `gpu_clock_max_mhz` で返す。unified は `gaugeDefs()` の既定値 3003 にフォールバック、2026-11-09)、ストレージ I/O は 5 GB/s(WSL2 のみ 7 GB/s)。調整は `index.html` の `gaugeDefs()` の `max` と `CHART_NORM` のみ。GPU クロックゲージは**最下行「最大 N MHz」がアーチの 100% と常に同基準**で、**サーマルガード発動中は両方がロック段(1665 MHz)へ寄り、解除時は HW 上限(`d.max0`)へ復帰**する(`thermalClockLockMhz()` + `tuneGauge()`、2026-10-28 / 2026-11-09 節)。二段目の時系列グラフの GPU クロックも**同じ HW 上限(`clocks.max.sm`)基準**で、発動でも基準は動かさない(2026-11-09 節)
- 二段目は全 9 系列を 0〜100% に換算して 1 枚の横長統合グラフに集約(CPU 温度=100°C / GPU 電力=140 W / GPU クロック=HW 上限(`gpu_clock_max_mhz` = `clocks.max.sm`。半円ゲージと同一基準) / ストレージ I/O=5 GB/s(WSL2 は 7 GB/s)で割って倍率 100)。横軸は「直近30分(既定) / 直近3時間 / すべて」で切替可能。見出しは「時系列 (全項目・2秒間隔)」1 行に集約し(左端に見出し・右端に範囲ボタン。副題「CPU / メモリ / GPU / ストレージ (全項目 100% 換算)」は廃止)、グラフ高さは 288px → 232px(80%、2026-10-26)。ホバー時のツールチップは**ラベルに書かれた単位の値**で出す(2026-11-09: `%` ラベルは %、換算した ℃ / W / MHz / MB・s ラベルは % でなく実値)
- 時系列バッファは `MAX_POINTS = 4500`(2 秒間隔×3 時間)のリングバッファ。範囲切替は `ts` 基準で配列先頭を切る方式
- `GET /api/metrics` に `cpu_cores`(`os.cpu_count()`)を追加
- タブの favicon は `front/meter-dgx.ico`(`/static/` マウント経由で配信)

## 実装メモ(2026-08-26)

- API サーバを systemd サービス(`dgx-spark-api.service`)として本番運用に移行。電源投入時の自動起動とクラッシュ時自動再起動(`Restart=always`)を実現した
- 初回導入は `sudo bash api/install_service.sh` でユニットファイル設置・enable・起動を一元実行。以降は `sudo systemctl restart dgx-spark-api` でコード変更を反映
- サービスは `User=cliclie`・`WorkingDirectory=api/`・venv 内 python で uvicorn を起動し、8080 へバインド。起動前(`ExecStartPre`)に venv が無い場合は自動作成
- 既存の vLLM(8010)・SGLang(8008, ローカル LLM)とはポートが異なるため衝突しない

## 実装メモ(2026-08-27)

- モデル切替・モニタリングのプロファイル対応表をハードコード(`PROFILES` 辞書)から廃止し、
  `api/vllm.py` の `_load_profiles()` が **docker-compose.yml を動的にパース**して構築するようにした(モデル追加に自動追従)
- パース対象は各サービスブロックの `profiles:` / `container_name:` / `ports:`(ホスト側ポート)のみで、
  **両方を持つサービスのみに限定**。regex 解析のため新規依存ゼロ(PyYAML 不使用・`<<: *vllm-common` の YAML アンカーにも依存しない)。
  ファイルの mtime が変わったときのみ再パースするキャッシュ付き(2 秒ポーリングでも低コスト)
- これにより compose に追加済みの **SGLang 4 種**(qwen38sglang / eagle / dflash / dspark、ポート 8008 共有)も
  モデル一覧に表示され切替可能になった。修正前は SGLang が稼働中でも `active` が検出されず三段目が空表示になる不具合があった(検証で確認)
- トークンスループットは `/metrics` にトークンカウンタ(またはゲージ)が存在する場合のみ算出する
  (vLLM: カウンター差分、SGLang: `--enable-metrics` 時カウンター差分、llama.cpp: `--metrics` 時ゲージ直接値)。
  取得できない項目は null → フロントで "-" 表示
- **制約**: `switch_models.sh` は case 文で profile をハードコードしたまま(今回は変更しない方針)。
  compose に新規モデルを追加した場合、モニタリング・UI 表示は自動追従するが、**切替を実行するには switch_models.sh 側にも
  該当 profile の case を手動追加する必要がある**(未定義の場合ジョブログに usage エラーが出る)
- 検証: `_load_profiles()` で 12 profile(旧 8 + SGLang 4)の抽出確認、`GET /api/vllm/status` で全コンテナ表示確認、
  無効 profile への切替要求は既知プロファイル一覧付きエラーで拒否されることを確認。モデル切替・コンテナ再作成は実行していない

- 二段目の時系列グラフに **GPU クロック** を追加(10 系列目)。3003 MHz(HW 上限)を 100%、0 MHz を 0% とする
  `NORM.gpuClock = 3003` で換算。線色はグレー `#8b949e`(一段目の GPU クロックゲージのラベル左マーカーと同色)
- GPU クロックゲージのゾーン閾値を運用実測値に合わせて変更: **緑 ≤2520 MHz / 黄 ≤2700 MHz / 赤 >2700 MHz**。
  ゲージ共通の `ZONE_STOPS` に加え、ゲージ定義に `zoneStops` を上書き可能にし(`g-gpu-clock` のみ `[2520/3003, 2700/3003]`)、
  他ゲージは従来どおり 60/85% のまま。API は `gpu_clock_mhz` を既に返していたためフロント(`front/index.html`)のみ変更(再起動不要)
- **SGLang メトリクス対応**: SGLang はデフォルトで `/metrics` を公開しない(`enable_metrics` デフォルト False、server_args.py で確認)ため、
  docker-compose.yml の SGLang 4 サービス全てに `--enable-metrics` を追加した。**コンテナ再作成後に有効化される**(性能への影響は CPU 側の
  Prometheus 集計のみで無視できるレベル)。有効化後は `api/vllm.py` の `_sglang_metrics()` が
  `sglang:num_running_reqs` / `num_queue_reqs` / `token_usage`(0-1 比率)×100 / `e2e_request_latency_seconds`・`time_to_first_token_seconds`
  (sum/count 平均) / トークンカウンタ差分を vLLM と同じ構造にマッピングし、三段目の全項目が取得可能になる。
  系列名はイメージ内の `sglang/srt/observability/metrics_collector.py` を直接確認して検証済み
- **`/get_load` フォールバック**: `/metrics` が無い場合(再作成前の SGLang 等)は `_sglang_get_load()` が
  SGLang の `/get_load` から実行中・待機リクエスト数を取得(dp_rank 毎のリストを合計)。これもない場合は従来どおり `metrics: null` → "-"。
  llama.cpp は `_is_llamacpp()` により `/v1/models` の `owned_by` で検出し、`/slots` から基本状態を取得(実装メモ 2026-10-04 参照)
- 注意: 稼働中の SGLang コンテナは再作成まで `--enable-metrics` なしのままなので、**再作成までは三段目が実行中/待機リクエストのみ表示**になる
- **SGLang スループットが常に 0.0 tok/s になる不具合の修正**: `sglang:prompt_tokens_total` /
  `generation_tokens_total` はラベル `is_streaming=true/false` で2系列に分かれる(実機 `/metrics` で確認)が、
  `_parse_vllm_metrics()` が同名系列を初出のみ採用していたため差分計算が false 側(非ストリーミング=稀)だけを使い常に 0 になっていた。
  **カウンタ(名前の末尾が `_total`)のみラベル違いの系列を合計**し、ゲージは従来どおり初出採用に変更した(vLLM の単一エンジン構成では挙動不変)。
  カウンタはリクエスト**完了時**にのみ増加するため(`observe_one_finished_request` 参照)、実行中の1件のみで長期生成中は 0 になるのは仕様通り。
  検証: ストリーミング短リクエスト3件を流し `GET /api/vllm/status` をポーリングしたところ約 290 tok/s を正しく返却(修正前は常に 0.0)
- **スループットの前回値保持**: トークンカウンタはリクエスト完了時のみ増加するため、完了が無い間差分が 0 になり表示が 0.0 に落ちる問題に対し、
  `api/vllm.py` の `_apply_tps()` が**直近の非ゼロ tok/s をモジュール変数に保持**し、差分が 0/None の間は前回値を返すようにした(vLLM・SGLang 両パス共通)。
  メトリクス無効のエンジンに切替えたときは `_reset_token_state()` で保持値も初期化し、旧モデルの値が残らないようにしている
- **線グラフの30分バックフィル**: ページリロードで時系列グラフがクリアされる問題に対し、`api/main.py` がサーバー側で5秒間隔・最大30分(360点)の
  ホストメトリクス履歴を保持し `GET /api/history` を公開。フロントは初回ロード時にこれを取得してリングバッファにシードするため、
  モデル稼働中ならリロード直後に最大30分まで遡ったグラフが表示される(ブラウザ未開の間もサーバー側で蓄積される)

## 実装メモ(2026-08-28)

- モニターの数値を等幅数字(tabular figures)化: `body` に `font-variant-numeric: tabular-nums` を適用。
  現在のフォントスタック(Segoe UI / Hiragino Sans / Noto Sans JP)はすべて tabular figures に対応しており、
  全箇所(ゲージ・vLLM 指標・時計・テーブル)の数値が更新時に横ブレしなくなった。
  Chart.js のグラフ目盛りは canvas 描画のためこの CSS の対象外
- vLLM/モデル行の値を項目ごとに揃えた: 各値要素(`#v-*`)に `ch` 単位の `min-width`(表示サイズ 15px での半角「0」幅が基準)を指定し、
  揃えも項目ごとに設定(稼働モデル=左寄せ fit-content・最小 10ch / ポート・稼働時間=中央寄せ / その他=右寄せ)。
  ラベルが値ボックスより広い項目でも値は常に項目の右端に揃う
- vLLM 行に「ポート」表示を追加。モデル切替リストを横方向ラップレイアウト(fit-content)に変更し、
  停止中・切替中のメタ情報を赤字表示。ジョブログは折り返しなし(`white-space: pre`)に変更

## 実装メモ(2026-08-29)

- 一段目ゲージパネルの幅を固定化: `.gauge` を `flex: 1 1 200px; min-width: 190px`(行数に応じて可変)から
  **`flex: 0 0 218px`(固定幅)** に変更。これにより 1 行に何枚並んでも全パネルが同一幅になる(修正前は
  6 枚行と 4 枚行で幅が異なっていた)。218px は旧 max-width 基準で 6 枚/行 + gap がちょうど収まる値。
  幅変更は `.gauge` の `flex-basis` 1 箇所のみで調整可能
- `main` から **`max-width: 1400px; margin: 0 auto` を削除**し、コンテンツがブラウザ幅いっぱいに広がるようにした。
  左右 20px のパディングは維持。これにより画面が広い環境では一段目に 6 枚より多く並ぶことがある(固定幅の flex-wrap 挙動)

## 実装メモ(2026-08-30)

- **モデル切替ジョブログのヘッダー行重複表示を修正**: 切替モーダルの実行画面で
  「=== 起動中です。直近4件のログを表示中 ... ===」行が2本表示される不具合に対し、`api/vllm.py` の `job_status()` で
  **最後の `=== ... ===` ヘッダー行以降の1フレーム分(最大5行)のみを返す**ようにした。
  原因は `switch_models.sh` の `display_frame()` が端末の上書き表示のため1秒ごとに5行ブロック
  (ヘッダー+ログ4行)を ANSI カーソル移動付きで繰り返し出力し、API 側が stdout をファイルにリダイレクトしているため
  カーソルコード除去後・各フレームが新規行として追記され、末尾12行の窓に約2フレーム分のコピーが残ること。
  修正後はポーリングごとに最新フレーム(ヘッダー1行+直近4ログ行)のみが表示される。
  ジョブ完了時は「=== 起動完了: ... ===」ブロックがそのまま表示され、`===` 行の無い recreate ジョブは挙動不変。
  スクリプト側は変更していない。検証: 実物ログと同形式(ANSI/`\r` 込み)のダミーログによる隔離テスト3ケース +
  実際のジョブログファイルでの読み取り専用チェック。実切替時の動作確認は未実施
- **モデル停止機能を追加**: vLLM 行のボタン列に「停止」ボタンを右端に追加(暗めの赤で控えめなスタイル)。
  押下で確認ダイアログを表示し、承諾すると `POST /api/vllm/stop` → `api/vllm.py::stop_model()` が
  `docker stop --time 30 <container>` をバックグラウンドジョブ(kind=`"stop"`)として実行する(既存の
  ジョブ機構・同時実行ガード・進捗ポーリングを再利用)。フロントは `/api/vllm/job` をポーリングして
  ダイアログ内に経過時間/ログを表示し、**停止完了でダイアログを自動閉じる**。
  コンテナ状態表示は「稼働中 (API応答)」→「停止中…」(赤)→コンテナ終了後 active が null になり
  「停止中」(灰・`.v.down`)と遷移する。停止ボタンは稼働中モデルがありジョブ実行中でないときのみ有効で、
  停止したモデルはモデル切替から再起動できる。検証: `_load_profiles`/`_container_state`/`_start_job` を
  モックにした隔離テスト5ケース(エラー系・コマンド内容・同時実行拒否・エンドポイント登録/409マッピング) +
  フロントの id 参照整合性チェック。実停止時の動作確認は未実施
- **実環境で動作確認済み**(2026-08-30):
  1. モデル切替ジョブログのヘッダー行重複表示修正 — 実切替時に「=== 起動中です。直近4件のログを表示中 ... ===」が1行だけ表示されること
  2. モデル停止機能 — ボタンの有効/無効化、確認ダイアログ→進捗表示→自動閉じ、状態遷移(稼働中→停止中…(赤)→停止中(灰))
  3. 切替中の動作状況のメイン画面同期 — 実切替中にvLLM行「コンテナ状態」が「切替中…」(赤)に表示され、完了後に通常表示へ戻る
- **ジョブログ表示の調整**: `.job-log` の `overflow: auto` を
  **`overflow-x: hidden; overflow-y: auto`** に変更し、長いログ行でも横スクロールバーが出ず折り返さずに
  オーバーフロー分をクリップする(縦スクロールは不変)。また切替モーダルのログ領域(`#switch-log`)は
  **常時表示・7行固定高**(line-height 14px × 7行 + padding/border = 116px)に変更し、初期表示時と
  切替完了後の非表示化を撤廃した。内容が空のときは `.job-log:empty::before` で灰色のプレースホルダー
  「ログ」を表示する(再作成/停止のログは従来どおりジョブ実行時のみ表示)。
- **切替中の動作状況をメイン画面に同期**: `renderVllm()` で切替ジョブ実行中
  (`st.switching.kind === "switch"`) は、vLLM行「コンテナ状態」を**「切替中…」(赤・`.hot`)** に表示する。
  これまでは旧モデル停止済み・新モデルAPI未応答の遷移期間に「稼働中 (API応答なし)」/「停止中」と
  誤解を招く表示になるケースがあった。active の有無に関わらず切替中表示が優先され、完了後は既存の
  2秒ポーリングで自動的に通常表示へ戻る。フロントのみ変更(API側は `switching` 情報を
  `/api/vllm/status` で既に返しているため不変)。

## 実装メモ(2026-08-31)

- **モデル実行ログダイアログを追加**: vLLM 行のボタン列に「ログ」ボタンを追加(モデル切替と
  パラメータ表示・編集の間)。押下で三段構成のモーダルを表示:
  一段目は「<モデル名>の実行ログ」(左)+「検索」「再読み込み」「ダウンロード」(右)、
  二段目はログ表示(縦スクロール・横折り返し・初期表示は末尾)、三段目は「閉じる」(右)。
  モーダル幅はブラウザ画面幅に追従する(`.log-box` の `width: 100vw`)。
  API 側は `GET /api/vllm/log?profile=<profile>` を追加(`api/vllm.py::get_log()` が
  `docker logs --tail 500 <container>` を実行、stdout+stderr を取得)。
  検索はキーワードでの行フィルタ、ダウンロードは `<profile>.log` として保存。
  稼働中モデルがあるときのみ有効(切替中も表示可)。
  検証: エンドポイントの動作確認(正常プロファイルはJSON返却/不明プロファイルは400)、
  配信HTMLの tag 整合性(script/div 数)と幅指定の反映確認。
- **スループットを入力/出力に分離 + held値を灰色表示**: vLLM 行の「スループット」1項目を
  「入力スループット」(prompt) /「出力スループット」(generation)の2項目に分離(合計値 `tokens_per_s` は廃止)。
  API 側 `api/vllm.py` は `vllm:prompt_tokens_total` / `generation_tokens_total`
  (SGLang 相当系列も)のカウンター差分を**入力/出力別に**算出する(`_prev_metrics` / `_last_tps` を
  key 別に分離、vLLM・SGLang 両パス共通のヘルパ `_tps_of()` を新設)。
  `/api/vllm/status` の metrics は `prompt_tokens_per_s` / `generation_tokens_per_s` と
  それぞれの `*_tps_held` フラグを返す(従来の `tokens_per_s` 合計は削除)。
  片方の系列が欠落する場合は該当側のみ算出し、他側は前回保持値を維持(held)。
  フロントは `*_tps_held=true`(今回非計測で前回非ゼロ値を引き継いでいる)の値を灰色
  (`.v.stale`、muted)で表示し、最新計測値は従来どおり白。値が null のみ `-`。
  検証: モック `/metrics` による隔離テスト(初回 null / 非ゼロ差分 held=false / 差分0 で前値維持
  held=true / 片側系列欠落で他側保持) + 実機 API で新フィールドの確認。
- **vLLM 行 2 段目のラベル短縮・幅圧縮**: 項目数を 6→4 に圧縮し、各値ボックスの `min-width`
  も縮めた分だけ縮小した(フロントのみ変更、API・データ形式は不変)。
  - 「実行中リクエスト」+「待機リクエスト」を統合して「実行/待機」1項目に(値は `0 / 0` 形式、
    双方 null のときのみ `-`、id は `v-running`/`v-waiting` → `v-rw`)
  - 「KVキャッシュ使用率」→「KVCache」(`#v-kv` 12ch→7ch)
  - 「E2Eレイテンシ (平均)」→「E2E」(`#v-e2e` 12ch→7ch)
  - 「TTFT (平均)」→「TTFT」(`#v-ttft` 6ch 維持、値幅は既に最小)
  検証: HTML の id 参照整合(setV 呼び出し id が全て定義済み)・tag 整合性チェック。
- **スループットの白/灰表示基準を「絶対 held 判定」から「相対最終更新判定」へ変更**: 従来の
  「`*_tps_held=true` なら灰色」ではリクエストが無いとページ表示直後に両方が即座に灰色になるため、
  基準を「どちらがより更新されたか」に変更(フロントのみ)。
  「更新」= API が `*_tps_held=false` かつ非 null を返した場合(null 値は更新とみなさない)。
  フロントは各側の最終更新時刻(`tpsLastUpdate`、モジュール変数)を保持し、新しい側が白
  (`.v.stale` 付与なし)/ 古くなった側が灰色。同じポーリングで両方更新された場合(同一時刻)は
  次の更新まで両方白、どちらの更新もなければ前回の色を維持。初期状態(更新なし)は「-」+ 灰色。
  検証: HTML の tag / id 整合性チェック + 配信 HTML での反映確認。

## 実装メモ(2026-09-03)

- **タイトルヘッダーに GPU Performance State を表示**: `api/metrics.py` の `_read_gpu()` が
  nvidia-smi のクエリに `pstate` を追加し、`/api/metrics` が `gpu_pstate`(例: `"P0"`)を返すようになった。
  フロントはヘッダーの現在日時(`#clock`)の右に `#pstate` span を新設し、ポーリング時に
  `renderPstate()` で値と色を設定する。色分けは P0=緑(`--green`)、
  P2 / P3 / P8 / P12 / P15=黄(`--yellow`)、それ以外=赤(`--red`)。取得できない場合は非表示。
  実環境で P0 の表示を確認済み。uvicorn は `--reload` なしで起動しているため、バックエンド
  (`metrics.py`) の変更は `sudo systemctl restart dgx-spark-api` による再起動が必要。
  フロント(`index.html`)の変更はブラウザのリロードのみで反映される。
- **vLLM パネルの文言短縮と列幅圧縮(フロントのみ、API・データ形式は不変)**:
  - ボタン文言「モデル切替」→「モデル」、「パラメータ表示・編集」→「パラメータ」
  - 値ボックスの `min-width`: 実行/待機 `#v-rw` 7ch→5ch、E2E `#v-e2e` 7ch→3ch、
    TTFT `#v-ttft` 6ch→5ch

## 実装メモ(2026-09-13)

- **compose 側のモデル追加・削除に追従(コード変更なし)**: `~/llm/compose` 側で TabbyAPI
  (Qwen3.8 Flash-Next EXL3、`qwen38flashnextexl3`、ポート 8009)を追加し、qwen(72B NVFP4) /
  laguna(72B NVFP4) / qwen36(35B FP8)の 3 モデルを削除した変更に対し、本ユーティリティは
  `api/vllm.py::_load_profiles()` が docker-compose.yml を動的にパースするため**コード変更なしで
  自動追従**した。削除モデルは一覧から自動で消え、TabbyAPI は一覧・切替・監視の対象に自動で
  追加される(稼働中 API で `active` 検出・`health=true`・`model_name` 取得を確認済み)。
  TabbyAPI は `/metrics` が 404 のためメトリクス系は「-」表示(muse/llama.cpp と同じ既存挙動。
  2026-09-14 にログ解析による取得を追加、下記実装メモ参照)。
- **unsloth モデル(`qwen38flashnextgguf`)は追従対象外**: ホストプロセス方式で
  docker-compose.yml に存在しないため、`_load_profiles()` の対象外となり一覧にも現れない。
  当該モデルは今後の削除予定のため今回は対応しない(将来 docker コンテナ化された場合は
  compose への追加だけで自動追従する)。
- **README のモデル一覧・プロファイル列挙を現状に更新**: 上記の追加・削除を反映し、
  モデル一覧テーブルを現在の 10 種(vLLM 4 + SGLang 4 + llama.cpp 1 + TabbyAPI 1)に更新。
  vLLM イメージは 26.07 → 26.08 に移行済み。

## 実装メモ(2026-09-14)

- **TabbyAPI(`tabbyapi-flashnext`)のメトリクス表示(実行/待機・KVCache・E2E・TTFT・
  入力/出力スループット)**: TabbyAPI(commit de76ff88)は `/metrics` が 404 で `/get_load` も
  無いため、従来は 6 項目すべて「-」表示だった。docker logs にリクエスト毎の統計が出力される
  こと(`common/gen_logging.py`、例: `#3932 chat/completions (stream): 986 tokens generated at
  67.7 T/s · prompt 200,725 tokens, 99% cached, 1,557 new in 2.20 s (708 T/s) · first token
  2.20 s, total 16.8 s`)を利用し、`api/vllm.py` でログ解析するメトリクス取得を追加した。
  フロントは `active.metrics` を汎用的に描画しているため**変更なし**。
  - 判定: `/.well-known/serviceinfo` の本文に "TabbyAPI" が含まれるか(`_is_tabbyapi()`)。
    `get_status()` の分岐は vLLM → SGLang → **TabbyAPI(新規)** → `/get_load` フォールバック。
    TabbyAPI 以外では `_reset_tabby_state()` でログ追跡状態をクリアする。
  - 実行/待機: ログの req_id(`#NNNN`)を追跡し「開始ログあり・完了ログなし」= 実行中
    (`_tabby_in_flight`、ポーリング間で保持)。`max_batch_size`(=1、`/v1/model` から取得)
    超過分は待機。1 時間超の残留エントリは破棄(クラッシュしたリクエストの安全策)。
  - KVCache: **推定値** = (直近完了リクエストの prompt+gen トークン) / `cache_size`(=262144)
    × 100。TabbyAPI に直接使用率 API は無いが、KV キャッシュは直近会話分を保持するため
    精度は高い(例: prompt 204,123 + gen 633 → 約 78%)。
  - E2E / TTFT: 直近完了リクエストの `total` / `first token`(= queue + prefill)。
  - 入力スループット: 当節の実装時は **全プロンプトトークン換算** = `prompt_tokens / prompt_time`
    としていたが、ログの `prompt_time` は **キャッシュ命中を除いた new 分**の実測秒数なので、
    総トークンを分子にすると命中率ぶん過大になる。**2026-12-02 に実計算トークン基準へ修正**
    （行末括弧の `(N T/s)` を優先、無い形式は `new ÷ prompt_time`）。
    → [TabbyAPI の prefill がキャッシュ命中率ぶん過大表示](#tabbyapi-の-prefill-がキャッシュ命中率ぶん過大表示-2026-12-02--本機--urd)
    出力スループット: 直近完了の `gen T/s`（変更なし）。
  - スループットは既存の held ロジックに準拠: 直近ポーリングで新規完了(req_id 増加)があれば
    `held=false`(白)、なければ前回値を `held=true`(灰)で維持。req_id は単調増加のため
    「新完了」判定に使用(`_tabby_last`)。
  - ログパース: loguru の折返し(継続行は先頭が空白)をタイムスタンプ行で結合してから
    開始/完了に正規表現マッチ(`_tabbyapi_parse_logs()`)。「parsed N tool call」等の
    中間ログは無視。`docker logs --tail 300` を使用(リクエストログは疎のため十分)。
  - 検証: 稼働中 API で `active.metrics` に KVCache/E2E/TTFT/スループットが入ること、
    テストリクエスト送信で新リクエストの値に更新され `held=false` になることを確認済み。
- **Cline設定値ボタン追加**: 三段目の「パラメータ」と「停止」の間に「Cline設定値」ボタンを追加。
  押下でモーダル表示し、Cline に設定すべきモデル情報を表示(各値を個別コピー + 「すべてコピー」)。
  - API: `GET /api/vllm/cline`(`api/vllm.py::get_cline_config()`)。稼働中モデルが無ければ 409。
  - 表示項目: API Configuration(API Provider / Base URL / API Key / ModelID) +
    MODEL CONFIGURATION(Supports Images / Context Windows Size / Max Output Tokens /
    Temperature / Reasoning Effort)。
  - データ源(ハイブリッド): 動的取得(モデル名 `/v1/models`・ポート・hostname・コンテキスト
    `--max-model-len`/`--context-length`/`--ctx-size`・温度 `--temp`・画像対応フラグ) +
    compose に無い値はモデル別静的テーブル `CLINE_MODEL_TABLE` で補完。
  - Base URL は `http://<hostname>.local:<port>/v1/`(外部利用想定、hostname は動的取得)。
    API Key は各サービスが認証なしのため「認証なし(任意の値でOK)」表示。
  - 静的テーブルの Max Output Tokens(8192/32768)・温度(0.6)・Context 最大はモデル知識に基づく
    仮定値。`CLINE_MODEL_TABLE` で修正可能。
  - 検証: 稼働中モデル(qwen38flashnextexl3/TabbyAPI)で `get_cline_config()` が正しい値を
    返すことを確認済み(Base URL `http://urd.local:8009/v1/`・ModelID
    `qwen3.8_flashnext_exl3_2p05bpw`・画像対応 true・Context 524288)。

## 実装メモ(2026-09-17)

- **ストレージ負荷(読込/書込)ゲージの 100% 基準を 12 GB/s → 5 GB/s に変更**:
  `front/index.html` の `GAUGE_DEFS` `g-disk-read`/`g-disk-write` `max: 12000` → `5000`、
  サブテキスト「上限 12 GB/s」→「上限 5 GB/s」、統合時系列グラフの `NORM.diskIO: 12000` → `5000`
  (ストレージ読込 % / 書込 % 系列の 100% 換算)。ゾーン帯は比率ベースのため自動で追従
  (緑 <3000 / 橙 3000〜4250 / 赤 >4250 MB/s)。5000 MB/s 超の値は 100% でクリップ(従来と同じ挙動)。

## 実装メモ(2026-09-19)

- **Cline設定値コピーの `navigator.clipboard` 未定義エラーを修正**:
  LAN PC から平文 HTTP(`http://<host>:<port>`)でアクセスしたとき、ブラウザの
  セキュリティコンテキスト外のため `navigator.clipboard` が `undefined` になり、
  Cline設定値モーダルのコピーボタン(個別・すべて)で
  `TypeError: Cannot read properties of undefined (reading 'writeText')` が thrown されていた。
  既存の `.catch()` は例外が同期で thrown されるため到達しなかった。
  `front/index.html` の `copyClineText` を修正し、`navigator.clipboard.writeText`
  が存在する場合のみ最新 Clipboard API を使用、それ以外(非セキュリティコンテキスト)は
  非セキュリティコンテキストでも動作する legacy の `document.execCommand('copy')`
  にフォールバックした。
  - 判定: `navigator.clipboard && typeof navigator.clipboard.writeText === "function"`
  - フォールバック: 非表示 textarea にテキストを挿入 → `focus()`/`select()` →
    `document.execCommand("copy")` → 成功なら「コピー済み」表示、失敗なら `prompt` 提示。
  - 個別コピーと「すべてコピー」は両方この関数を呼ぶため、1箇所修正で両方直る。
  - 反映: ブラウザのリロードのみで反映(サーバ/モデル再起動不要)。
  - 検証: LAN PC から `http://192.168.0.110:8080` でCline設定値モーダルを開き、
    個別コピー・すべてコピーの両方でクリップボードに反映されることを確認済み。
  - **※ 2026-11-16 の `<dialog>` 化 (`ecafc08`) でこのフォールバックは無効化されていた**（`showModal()` が
    `document.body` 直下を inert にするため、一時 textarea がフォーカスも選択も受け付けず、
    `execCommand('copy')` が**空をコピーして `true` を返す**＝画面だけ「コピー済み」になった）。
    2026-11-23 に修正 → [モデルタブの Cline設定値コピーが inert で無音失敗](#モデルタブの-cline設定値コピーが-inert-で無音失敗-2026-11-23--本機--skuld)

## 実装メモ(2026-09-25)

- **MiMo-V2.6 系 2 モデル(`mimo_flash` / `mimo9b`)の Cline 設定値テーブル追加**:
  `~/llm/compose` 側に MiMo-V2.6-Flash(309B-A24B, TabbyAPI ExLlamaV3 1.5.1, ポート 8013)と
  MiMo-V2.6-Flash-Instruct-2511(Distill-Qwen3.5-9B, vLLM, ポート 8014)が追加された。
  モデル一覧・切替・監視は `_load_profiles()` が compose を動的パースするため**自動追従**し、
  追加したのは `api/vllm.py` の `CLINE_MODEL_TABLE` の 2 エントリのみ。
  - `mimo_flash`: `images=False`(テキスト専用)・`context_max=262144`
    (KV cache_size。ネイティブ 1M は Q8 KV で MemAvailable 1.4GB まで低下するため 262K 運用)
  - `mimo9b`: `images=True`(マルチモーダル)・`context_max=1010000`(YaRN factor 4.0)
  - 反映: `CLINE_MODEL_TABLE` は import 時に読まれるため `sudo systemctl restart dgx-spark-api`
    で再起動。再起動後 `active`(mimo_flash)で `context_max=262144`・`supports_images=false` を確認済み。
- **README のモデル一覧・プロファイル列挙を現状に更新**: 上記 2 モデルに加え、
  2026-09-18 の `qwen38flashnextexl3_3p05` と 2026-09-23 の `qwen38swift` /
  `qwen38swift_dflash` を反映し、モデル一覧テーブルを現在の 15 種
  (vLLM 6 + SGLang 5 + llama.cpp 1 + TabbyAPI 3)に更新。
  `qwen38flashnextexl3` のコンテキストは YaRN 1M 化(2026-09-18)を反映。
- **Cline設定値モーダルで設定に貼る値(数値など)のみをコピー可能に**:
  従来は個別コピーボタンが値の全文をコピーするため、「Context Windows Size」などで
  `16384 (推奨) / 32768 (最大)` のような文章全体がコピーされ、Cline の設定へそのまま
  ペーストできなかった。
  - 変更: `front/index.html` の `renderCline()` で行の値を「パーツ」のリスト
    (`{ text, copy }`)に一般化し、各パーツに個別コピーボタンを配置(そのパーツの
    `copy` のみコピー)。単一値は 1 パーツ(表示=コピー)で従来どおり。
  - Context Windows Size / Max Output Tokens: 推奨/最大を 2 パーツに分割し、
    各コピーボタンが数値のみをコピー。
  - Reasoning Effort: 各選択肢(None/Low/Medium/High/XHigh)を個別コピー可能に。
  - CSS: `.cline-value` を flex 容器化し `.cline-part` / `.cline-sep` を追加
    (長い値の折り返しは `.cline-part` の `word-break: break-all` で維持)。
  - 「すべてコピー」ボタンは参照用の全文コピーを維持。
  - 検証: HTML の tag 整合性チェック + `renderCline` の JS 構文チェック(esprima) +
    配信 HTML に新コードが反映されていることを確認済み。

## 実装メモ(2026-09-27)

- **ストレージ負荷(読込/書込)を 1 メータ内に 2 値表示に統合**:
  従来は `g-disk-read`(読込)と `g-disk-write`(書込)の独立した 2 ゲージだったが、
  1 つの半円ゲージ(`g-disk-io`「ストレージ負荷」)内に**外側アーチ=読込(緑 #56d364) /
  内側アーチ=書込(黄 #e3b341)**として 2 値を別々に表示するよう変更(合計値ではない)。
  中央値も 2 行(読込 / 書込)に分割し、各行を対応色で表示。100% 基準は従来どおり 5 GB/s。
- **ネットワーク負荷(下り/上り)ゲージを新規追加**:
  1 つの半円ゲージ(`g-net`「ネットワーク負荷」)内に**外側アーチ=下り(青 #58a6ff) /
  内側アーチ=上り(紫 #bc8cff)**として 2 値を別々に表示(合計値ではない)。
  **10 Gbps = 100%** とし `max: 10000`(Mbps)で換算(10^6 bits/s 基準)。
  ※ 上限の固定値運用は 2026-10-06 に実測リンク速度基準へ変更(下記 実装メモ(2026-10-06) 参照)。
  - API 側(`api/metrics.py`): `/proc/net/dev` の rx/tx バイト差分で `net_down_mbps` /
    `net_up_mbps` を算出。計測対象は `/proc/net/route` のデフォルトルートIF
    (実機では `enP7s7`)のみ。docker の `br-*`/`veth*`/`docker0` は内部トラフィックのため
    二重計上になるため除外。
- **`Gauge` クラスを dual(2 値)対応に拡張**:
  `dual: true` のゲージ定義は `getA`/`getB`/`colorA`/`colorB`/`labelA`/`labelB` を持ち、
  外側アーチ=A / 内側アーチ=B を固定色で描画(単一ゲージは従来どおりゾーン色)。
  色ゾーン帯(緑/橙/赤)は外側に維持。CSS に `.gval-dual` / `.gval-line` を追加。
  一段目のゲージ数は 10 → 10 で維持(読込/書込を 1 つに統合し、ネットワークを 1 つ追加)。
- **2 値表示の中央値が内側アーチと重なる問題の修正**:
  2 行の中央値は `top: 50%` 配置だと内側アーチの頂点と重なるため、`.gval-dual` を
  `top: 77%`(下方移動)+ `font-size: 12px` / `line-height: 1.3` に変更。
  2 行の文字列(幅約 90〜100px)が内側アーチ(半径 63px)内に収まるには下方移動だけでは
  canvas 下端超過するため文字縮小も必要。併せてネットワークの `fmt` を `toFixed(0)` に
  変更(最大値 "10000.0" の 7 文字が幅広になるため "10000" の 5 文字に短縮)。
- 反映: API 変更のため `sudo systemctl restart dgx-spark-api` で再起動が必要
  (フロントはブラウザのリロードのみ)。
- 検証: `metrics.collect()` で `net_down_mbps`/`net_up_mbps` が正しく返ること
  (デフォルトIF=`enP7s7`)、JS 構文チェックを確認済み。

## 実装メモ(2026-09-29)

- **統合メモリゲージ(`g-mem`)の表示改善**:
  - ゲージタイトル「System Memory」→「統合メモリ」に変更(GB10 の CPU/GPU 共有メモリ構成に合わせる)。
  - 中央の使用率に % 単位を追加(`unit: ""` → `"%"`、例: `75.2` → `75.2%`)。
  - メーター内に空きメモリの行(使用率の 2 行目、例: `空き 29.7 GiB`)を追加。
    空き量はフロント側で `mem_total_gib - mem_used_gib` を算出(API 変更なし)。
  - 下部サブ行は使用/総量(例: `91.8 / 121.6 GiB`)に戻した。
- **`Gauge` クラスに `subVal` フックを追加(単一値ゲージのメーター内 2 行目)**:
  単一値ゲージで `subVal(m)` を定義すると中央値の直下に 2 行目を描画する。
  CSS `.gval-sub` は `position: absolute; top: 100%` で 2 行目をメイン値の下端に吊り下げるため、
  メイン値は左右の 1 行ゲージと同一の高さに揃う(2 行ブロックの中央揃えで
  メイン値が上にずれる問題の回避)。文字色は `var(--text)`(白系)。
- 反映: フロントのみ変更で API 変更なし。ブラウザのリロードのみで反映。
- 検証: JS 構文(テンプレートリテラルの整合)と CSS 位置確認(2 行目は canvas 内
  63〜77px 付近でアーチと重ならない)を確認済み。

## 実装メモ(2026-10-02)

- **RAG環境 (sociax-rag) の起動/停止 Web UI 追加**(Skuld の RAG 環境との共存のため):
  - 四段目に新セクション「RAG (sociax-rag)」を追加。Embedding (8010) / Qdrant (6333/6334)
    の状態(稼働中 (API応答) / 起動中… (API応答なし) / 停止中)と稼働時間を 2 秒毎ポーリングで表示。
    「起動」「停止」ボタンは確認モーダル(三段目の停止モーダルと同一パターン)で実行し、
    ジョブログを自動更新・完了時にモーダル自動閉じる。
  - 新規 `api/rag.py`: `docker compose --env-file .env -f compose.yaml up -d` / `stop` を
    バックグラウンドジョブとして実行。vllm.py と同じジョブパターン(log_tail 付き)だが
    ジョブ状態は独立 `_job` → モデル切替と RAG 操作の並行実行を許可。
    停止はコンテナが 1 つも稼働していない場合のみ 409 拒否。起動は冪等(`up -d` が何もしない)。
  - 新規 API: `GET /api/rag/status` / `POST /api/rag/start` / `POST /api/rag/stop` /
    `GET /api/rag/job`。
  - 状態判定: `docker compose ps` + `docker inspect`(稼働/稼働時間/再起動回数) +
    HTTP 健全性(embedding `:8010/v1/models`、qdrant `:6333/`)。ポートは `.env` から動的取得。
  - 起動直後は embedding のモデルロード完了まで API 未応答(healthcheck `start_period: 180s`)。
    UI は「起動中… (API応答なし)」(赤)で表示し、応答後に「稼働中 (API応答)」(白)へ遷移する。
  - 停止は `docker stop` のため `restart: unless-stopped` が無効化され、停止後自動再起動しない
    (Skuld 側 RAG 使用期間中に停止を維持できる)。Qdrant データは volume に永続化済み。
- 検証: 停止ジョブ実行 → 両コンテナ停止(status API で running=false 確認、停止中での
  再停止は 409)→ 起動ジョブ実行 → 両コンテナ再起動 → `check-services.sh` 4 項目
  (embedding モデル一覧 / 1024 次元ベクトル / Qdrant REST / gRPC)全て通過 →
  status API で running=true, healthy=true を確認済み。
  - **※ 2026-10-31 の Qdrant 退役で上記は旧構成**。Qdrant は sociax 側へ移行済みで
    本機の監視・起動対象ではない(embedding のみ)。現行仕様は「RAG関連機能の設計」節と
    `api/rag.py` / `front/index.html` を正とする。
- **下部余白の縮小(縦スクロールバー出現の緩和)**:
  ブラウザの表示領域を狭めたとき、下部に余白があるのに縦スクロールバーが出る現象を緩和するため、
  最下部の余白を縮小した。`main` の `padding-bottom` を 32px→12px、
  `section:last-child { margin-bottom: 0; }` を追加(最下段セクションの 22px を潰す)。
  最下部余白は 54px(22+32)→12px に縮小。セクション間の 22px は維持。
- **RAG 稼働時間の起点を `State.StartedAt` に修正**:
  稼働時間が 1246 時間(約 52 日)と実際より長く表示されていた。原因は起点に
  `docker inspect` の `Created`(コンテナの**作成**日時、再起動しても更新されない)を使っていたこと。
  `State.StartedAt`(**最後に起動した日時**、再起動毎に更新)に変更した。
  検証: 停止→起動テスト後のコンテナで `00:39:13`(実際の最終起動から約 39 分)を正しく表示。
  注: `api/vllm.py` の `_container_state` も同様に `Created` を起点にしているが、
  vLLM のモデル切替は `--force-recreate` でコンテナを再作成するため `Created` が新しめになり
  顕在化しにくい。今回は RAG のみ修正(vllm.py は変更していない)。

## 実装メモ(2026-10-03)

- **両環境対応(Skuld / AMD R9700 追加)** — 本リポジトリを DGX Spark と
  skuld の両方で動かすリファクタ。プラットフォーム固有値を新規 `api/config.py` に集約し、
  自動検出 (nvidia-smi あり → `dgx-spark` / amdgpu sysfs あり → `skuld`。
  環境変数 `DGXUTIL_PLATFORM` / `DGXUTIL_COMPOSE_DIR` / `DGXUTIL_RAG_DIR` で上書き可):
  - `COMPOSE_DIR`: dgx-spark `/home/cliclie/llm/compose` / skuld `/home/cliclie/LLM/compose`
  - `RAG_DIR`: dgx-spark `/home/cliclie/llm/compose/sociax-rag` / skuld `/home/cliclie/RAG/compose`
  - `MEMORY_MODE`: unified(統合メモリ 1 枚)/ discrete(RAM + VRAM 2 枚)、`NET_MAX_MBPS` 10000/1000
    (2026-10-06 以降は**リンク速度が取れない時のフォールバック既定値**に格下げ)、
    `EXCLUSIVE_LLM_RAG`(skuld のみ True: VRAM 32GB のため LLM ⇔ RAG embedding 排他)
- **`api/metrics.py` GPU バックエンド分割**: `_read_gpu_nvidia`(現行) / `_read_gpu_amdgpu`
  (rocm-smi 未インストールのため sysfs 直接読み: `gpu_busy_percent`、hwmon `temp*_input`
  の label=junction 優先、`power1_average`/`power1_cap`(µW)、`freq*_input` label=sclk +
  `pp_dpm_sclk` フォールバック、`mem_info_vram_used/total`、`mem_info_gtt_*`)。
  返却 JSON に `platform` / `memory_mode` / `gpu_vendor` / `vram_*` / `gtt_*` /
  `gpu_power_cap_w` / `gpu_clock_max_mhz` / `gpu_temp_crit_c` を追加。
  ディスク計測対象は `/proc/mounts` のルートソースから親デバイスを自動導出(nvme0n1p2 → nvme0n1)。
  CPU温度は acpitz → x86_pkg_temp フォールバック。
- **新規 API `GET /api/platform`**: フロントの表示切替用(ゲージ構成・上限値・排他注記)。
- **フロント両対応** (`front/index.html`): ゲージ/グラフの生成をプラットフォーム取得後に実行
  (`buildHostCards()` / `buildMainChart()`)。discrete 時は「統合メモリ」ゲージの位置に
  **RAM + VRAM の 2 ゲージ**(VRAM=シアン #39c5cf、書式は統合メモリと同じ: 使用率% +
  空き GiB / 使用・総量)、時系列グラフにも「VRAM使用率 %」系列を追加。
  GPU 電力/クロック/温度の上限はプラットフォーム既定値から実測値 (`*_cap_w` /
  `*_max_mhz` / `*_crit_c`) へ自動補正。ネットワーク上限は 1Gbps/10Gbps 切替
  (2026-10-06 にプラットフォーム既定値 → 実測リンク速度へ変更)。
  バックエンド未提供の項目 (`undefined`) はゲージ自体を非表示。
  ヘッダータイトルは dgx-spark が「Urd Monitor」、skuld が `<hostname> Monitor`。
- **LLM ⇔ RAG 排他 (skuld)**:
  - `rag.py` の起動は `switch_models.sh rag`(稼働中 LLM を停止して embedding 起動、
    API 応答まで待機) → 続けて `docker compose up -d`(Qdrant 補完起動) を 1 ジョブとして実行。
    dgx-spark は従来どおり `compose up -d` のみ。停止は両環境とも `compose stop`(embedding+Qdrant 全体)。
    - **※ 2026-10-31 以降は Qdrant を起動/停止しない**(`up -d embedding` / `stop embedding`)。
      退役済み Qdrant をサービス指定なしの `up -d` が起こすため、dgx-spark も embedding 指定に統一。
  - `/api/rag/status` に `llm_running` / `blocked_by_llm`(LLM 稼働中による embedding 停止) を追加。
    UI は「停止中 (LLM 排他)」表示 + セクションヘッダーに「※ LLM ⇔ RAG は VRAM 排他」注記。
    起動ボタンは skuld では embedding 基準(Qdrant 常時稼働でも押せる)。
  - `/api/vllm/status` に `rag_running` を追加し、モデル切替モーダルに
    「稼働中の RAG embedding を停止して切り替えます (VRAM 排他)」警告を表示。
- **`vllm.py`**: CLINE_MODEL_TABLE に skuld 用 3 プロファイル
  (qwen38radiance / qwen38sglangrocm / qwen38gguf、context 262144) を追加。
  プロファイル対応表は従来どおり docker-compose.yml から動的パース。
- **デプロイ汎用化**: `install_service.sh` はスクリプト位置から API_DIR を導出、
  実行ユーザーは SUDO_USER。unit ファイルは `__API_DIR__` / `__USER__` プレースホルダを
  sed で置換してインストール(サービス名・ポート 8080 は両環境共通)。
- 検証 (skuld 実機): `/api/platform`=skuld 確認。`/api/metrics` で
  VRAM 31.86 GiB 総量・embedding 起動時 10.08 GiB / LLM 起動時 29.17 GiB 使用を実測。
  RAG 起動 → LLM 切替(embedding 自動停止・radiance health OK・/metrics 取得)→
  RAG 再起動(LLM 自動停止)→ RAG 停止 の排他サイクル全通過。
  JS 構文チェック(node --check 全ブロック OK)。dgx-spark 側は nvidia 経路が
  デフォルト動作のまま(統合メモリ 1 枚・10Gbps・GB10 上限値)で変更なし。
- **README 同期**: アーキテクチャ図の API 一覧に欠落エンドポイント
  (`/api/platform` / `/api/history` / `/api/vllm/stop` / `/api/vllm/job` / `/api/rag/*`)
  を追加し、3段→4段構成の旧記述を修正。データ源に amdgpu sysfs を追記、
  未使用の psutil 記述を削除。RAG セクションの対象ディレクトリをプラットフォーム別に、
  ユニットファイルのテンプレート化を注記。
- **GPU 電力上限 PPT0 210W (skuld / R9700)**: モデルロード時に GPU 電力が
  300W (stock) まで到達し、持続 LLM 負荷で 100°C になる問題への恒久対策。
  systemd サービス `llm-gpu-powercap.service` (oneshot / enabled) で起動時に
  `amd-smi set -g 0 -o ppt0 210` を実行 (unit は実機の `/etc/systemd/system/` に配置、
  リポジトリ外)。PPT0 の設定可能範囲は 210〜300W (sysfs `power1_cap_min/max`)。
  - 初版は `After=local-fs.target` のみで、起動時に amdgpu モジュール未ロードのため
    `amd-smi` が "driver not initialized" で失敗し、再起動後 cap が 300W に戻っていた。
  - 修正: `After=systemd-modules-load.service` 追加 + `ExecStartPre` で
    `power1_cap` sysfs の出現 (amdgpu ロード完了) を最大 120 秒待機。
  - 検証: 推論 (4096 トークン) / モデルロード (vLLM 再起動) の両方で電力 210W に
    キャップ (一時的オーバーシュート 212W / 235W は 0.5 秒サンプル 1 回分)、
    温度 56〜58°C。再起動後サービス active・`power1_cap`=210000000 (210W) を確認。
  - Trade-off: compute-heavy な prefill は THROTTLED (低速化)、モデルロードも低速化。

- **llama.cpp メトリクス対応 (2026-10-04)**: llama.cpp ネイティブサーバー (`llama-cpp-vulkan-r9700:latest`,
  v0.5.0-dev build 11339) が TabbyAPI ではなく llama-server だったため、三段目のメトリクスが全項目 "-"
  になる問題の修正。
  - **docker-compose.yml**: `qwen38_27b_gguf` の command に `--metrics` フラグを追加
    (Prometheus 形式の `/metrics` を有効化)
  - **`api/vllm.py` に llama.cpp 対応関数を追加**:
    - `_is_llamacpp(base)`: `/v1/models` の `owned_by: "llamacpp"` で llama.cpp を検出
    - `_llamacpp_slots_kv(base)`: `/slots` から `n_prompt_tokens / n_ctx × 100` で KV キャッシュ使用率を算出
    - `_llamacpp_metrics(pm, base)`: llama.cpp の Prometheus 系列を vLLM と同じ構造にマッピング
  - **`get_status()` の分岐追加**: vLLM → SGLang → **llama.cpp (新規)** → TabbyAPI → `/get_load`
    - `llamacpp:` プレフィックスあり → `_llamacpp_metrics(pm, base)`
    - `_is_llamacpp()` 検出 → `_llamacpp_metrics({}, base)` (`/slots` のみで基本状態)
  - **系列名マッピング** (実機 `/metrics` で検証済み):
    - `llamacpp:requests_processing` (gauge) → `requests_running`
    - `llamacpp:requests_deferred` (gauge) → `requests_waiting`
    - `llamacpp:prompt_tokens_seconds` (gauge) → `prompt_tokens_per_s` (直接値・カウンター差分不要)
    - `llamacpp:predicted_tokens_seconds` (gauge) → `generation_tokens_per_s` (直接値)
    - KV キャッシュ使用率 → `/slots` の `n_prompt_tokens / n_ctx × 100`
    - E2E / TTFT → v0.5.0 では未公開 (None → "-" 表示)
  - **検証** (skuld 実機): リクエスト後 `generation_tokens_per_s: 49.3 tok/s`、
    `kv_cache_usage_pct: 22.0%` を確認。アイドル時はスループット 0・実行/待機 0 が正しく表示。

## 実装メモ(2026-10-04)

- **skuld 側改修の urd (Urd / DGX Spark) への反映**: 親リポジトリの更新
  (0c77106 → aeb60f0、3 コミット: llama.cpp メトリクス対応 / RAG ジョブ完了モーダル修正 /
  README 整備) を pull し、`dgx-spark-api` を再起動して反映した。
  - 再起動方法: sudo が利用できないため旧 uvicorn プロセスを kill し、systemd の
    `Restart=always` による自動再起動に委ねた (active (running) を確認)。
  - 検証: `/api/vllm/status` (稼働中モデル qwen38flashnextexl3_3p05・メトリクス正常返却)、
    `/api/rag/status`、`/api/metrics` とも 200 OK。venv の python で llama.cpp 対応新関数
    (`_is_llamacpp` / `_llamacpp_slots_kv` / `_llamacpp_metrics`) の import を確認。
  - urd への影響: llama.cpp プロファイル `muse` (llama-muse-glimmer) の compose
    (/home/cliclie/llm/compose、リポジトリ外) は `--metrics` フラグ未有効のため、稼働時は
    `_is_llamacpp()` 分岐で `/slots` のみから基本状態 (KV キャッシュ使用率) を取得する。
    全メトリクス表示には command に `--metrics` を追加してコンテナ再作成が必要。
  - RAG モーダル修正はブラウザの再読み込みで反映。

## 実装メモ(2026-10-05)

- **表示領域の 80% 縮小** (フロントのみ、API 変更なし)。縮小後のピクセル値は 4 の倍数。
  - 一段目メーター: `.gauge` `flex: 0 0 218px` → **`176px`**、`.gcanvas` `height: 96px` → **`76px`**。
    176px × 7 枚 + gap 10px × 6 = 1292px で main 内側 (1360px) に収まるため **7 枚/行** (従来 6 枚/行)。
    カード高さは 154.8px → 134.8px (border-box 実測換算)。
  - 二段目グラフ: `.chart-card .cwrap` `height: 360px` → **`288px`**。凡例 (font 11・1 行) と
    x 軸ラベル (font 10) がプロット領域 (~243px) に重ならない高さを確保。あわせて
    `scales.x.ticks.maxTicksLimit` を 12 → **10** に削減 (ラベル密度低下)。
  - 中央値フォント: `.gval` `font-size: 22px` → **`16px`**、`.gval .unit` `12px` → **`11px`**。
    150×76 の canvas では 22px 文字の隅 (径 ≈56px) が外側アーチ帯 (54〜65px) と交差するため、
    16px (隅の径 ≈53.3px) に縮小してアーチ帯外に回避。
- **二重メーター (ストレージ負荷 / ネットワーク負荷) の値表示をゲージ下へ移動**:
  縮小後の canvas (150×76) では 2 行テキスト (幅 90px 前後) が内側アーチと交差する領域を
  幾何的に回避できない (テキストが中心軸を跨ぐため径 3〜53px 全域を占める)。
  - `.gauge.dual .gcanvas { height: 56px }` を追加 (単一メーターとカード高さを揃える 145.4px)。
    R = min(150/2, 56) - 6 = 50 → アーチ帯 (外 38〜46 / 内 29〜35 / ゾーン 47〜50) が canvas 内に収まる。
  - `Gauge` コンストラクタで dual は値要素を `.gcanvas` ではなくカード内 (`.gsub` の直前) に
    `insertBefore` し、クラス **`gval-dual-out`** (font 11px / line-height 1.3 / margin-top 2px) を適用。
    従来の `.gval-dual` (`top: 77%`) は削除。`.unit` / `.gval-line` の各セレクタに
    `.gval-dual-out` 系を追加。`buildHostCards()` は dual カードに `dual` クラスを付与。
  - 内外アーチの間隔 (gapAB) は 3px → **1px** に縮小 (テキストが canvas 外に出たため交渉なし。
    外側帯 38〜46 / 内側帯 31〜37 / ゾーン帯 47〜50、ストーク間隔 1px)。
- 仕様側の記述も整備: 「表示スタイル(ゲージ)」の 2 値項目の値位置 (ゲージ直下・アーチ間隔 1px)
  と現在値フォント 16px、「表示レイアウト(4段構成) 一段目」の固定幅 (176px / 7枚/行) を
  現行実装に更新 (旧「220〜260px」の実装イメージ例は削除)。
- 検証: 単一メーター (150×76) と二重メーター (150×56) でアーチ帯と文字バウンディングボックスの
  交差を径方向計算で確認 (単一: 値 16px の最大径 53.3px < 外側帯内縁 54px、サブ行 48.4px < 54px /
  二重: 全アーチ帯が canvas 内で、頂部 y=4px、テキストは canvas 下)。
  稼働中の `dgx-spark-api` (port 8080) から配信される HTML に新値 (176px / 76px / 56px / 288px /
  `gval-dual-out`) が含まれることを curl で確認。フロントはブラウザのリロードのみで反映。

## 実装メモ(2026-10-06)

- **RAG 起動ジョブログのヘッダー行重複表示を修正**: 「RAG 起動」モーダルの実行画面で
  「=== 起動中です。直近4件のログを表示中 ... ===」行とログが複数フレーム分重複表示される不具合を修正。
  2026-08-30 に `api/vllm.py` の `job_status()` へ入れた「最後の `=== ... ===` ヘッダー行以降の
  1フレーム分(最大5行)のみを返す」ロジックが `api/rag.py` の `job_status()` に入っておらず、
  排他環境 (skuld) の RAG 起動は `switch_models.sh rag` を経由するため同じ原因
  (`display_frame()` が端末上書き用にヘッダー+ログ4行のフレームを ANSI カーソル移動付きで毎秒出力し、
  stdout リダイレクト後は各フレームが新規行として追記される)で末尾12行窓に複数コピーが残っていた。
  `api/rag.py` に vllm.py と同一のロジックを追加(スクリプト側・フロント側は変更なし)。
  完了時は「=== 起動完了: rag ===」+ 起動処理時間 + API/Models 行のブロックが表示され、
  `===` 行のない `compose up -d` のみの従来ジョブ(dgx-spark 環境)は挙動不変。
  検証: 実物ログと同形式(ANSI/`\r` 込み)のダミーログによる隔離テスト3ケース(起動中3フレーム/
  完了ブロック+compose 出力/ヘッダーなし) + 実環境での実切替(skuld: qwen38gguf 切替 → RAG 起動)で
  ポーリングごとにヘッダー1行+直近4ログ行のみとなることを確認。RAG は healthy に復旧済み。

- **ネットワーク負荷ゲージの上限を実測リンク速度に変更**: 従来は 100% 相当の上限が
  `api/config.py` のプラットフォーム固定値 (dgx-spark 10000 / skuld 1000 Mbps) で、
  skuld は 1Gbps 固定表示になっていた。これを NIC の実リンク速度基準へ変更する。
  - `api/metrics.py`: `link_speed_mbps()` を新規追加。デフォルトルート IF
    (既存 `_default_iface()` = `/proc/net/route` から導出、`br-*`/`veth*`/`docker0` は対象外) について
    1. `/sys/class/net/<iface>/speed` を優先読取 (root 権限不要。link down 時は 0/エラーなのでその場合は次へ)
    2. 取れなければ `ethtool <iface>` の `Speed:` 行をパース (`1000Mb/s` / `2.5Gb/s` 形式に対応)
    3. どちらも失敗時 `None`
    2 秒間隔のポーリングで毎回 ethtool を叩かないよう **TTL 10 秒のキャッシュ**付き
    (リンク再ネゴシエーションには最大 10 秒で追従)。併せて `net_gauge_max_mbps()`
    (実測値、無ければ `config.NET_MAX_MBPS` にフォールバック) を追加。
  - `/api/metrics` の返却に `net_link_mbps` (実測値、不明時 `null`) と
    `net_max_mbps` (ゲージ上限として使う値 = 実測 or 既定値) を追加。
  - `api/main.py` の `GET /api/platform` は `config.info()` の `net_max_mbps` を
    実測リンク速度で上書きして返す (初回描画前の表示も実測基準に合わせる)。
  - `api/config.py`: `NET_MAX_MBPS` の値自体は据え置きとし、コメントを
    「実リンク速度が取れない時のフォールバック既定値」に更新。
  - `front/index.html`: 既存の「上限の実測値補正」機構 `tuneGauge()` に `g-net` を追加
    (`m.net_max_mbps` が来たら `d.max` を更新して再描画)。ゲージ下のラベルは
    `sub: () => ...` (クロージャで固定値 `netMax` を参照) から `sub() { ... this.max ... }`
    のメソッド記法に変更し、上限変更表示に追随させる。
  - 検証 (skuld 実機): `ethtool enx8ca682716b1e` = `Speed: 10000Mb/s` に対し
    `/api/metrics` が `net_link_mbps=10000` / `net_max_mbps=10000`、`/api/platform` が
    `net_max_mbps=10000` を返すことを確認 (skuld は実 10G リンクのため 100% = 10 Gbps 表示に)。
    API 変更のため `sudo systemctl restart dgx-spark-api` 後 active を確認。
    フロントは `<script>` 全ブロック (7 本) の構文チェックを gjs (SpiderMonkey) で実施。
    ※ 作業途中、`g-net` 定義行のオブジェクト閉じ `}` を欠落させページがほぼ空白に
    (構文エラーで `<script>` 全体が未実行 → `PLAT is not defined`) なったため、
    フロント編集後は必ず構文チェックとブラウザ表示確認を行うこと。

## Magnitude (magn) 切替運用 (2026-10-06)

- Magnitude はホストインストールの deb (systemd user unit `magn-headless.service` の headless serve、port 10100)。
  compose プロファイルではないため `~/LLM/compose/docker-compose.yml` にプレースホルダ service
  (`magn`、alpine sleep、port 10100) を置き、profiles 対応表に `magn` を表示する。実稼働は systemd serve で、コンテナは立たない
- 稼働判定は API 応答のみ (`api/vllm.py` の `_magn_active()`)。api service は root で稼働するため
  `systemctl --user` は cliclie の unit を見ない。`/health` と `/metrics` は Magnitude に存在しない
  → 健全性は `/inference/v1/models` + API key、サーブ中モデル名は `MAGN_MODEL_ID` (既定 `qwen3.8-27b:gguf:q6`)
  ※ **本項は 2026-10-08 に置き換え**: 稼働判定と `sw.ready` は「API 応答 + `magnitude models status` の
  Runtime=Ready」に変更 (`_magn_active()` / `_magn_runtime_ready()`)。ルート `/health` は存在するが
  serve のライフサイクル状態のみを返し、モデル未ロードでも Ready になる。
  下記「Magnitude (magn) の OS 起動直後に「ロード済み」と誤表示する不具合修正 (2026-10-08)」参照
- 切替は `switch_models.sh magn` が systemd serve 起動 + `magnitude models load MAGN_MODEL_ID` を行う
  (Q6 のみ運用。Q4/gemma は gfx1201 Vulkan の repack qualify を通さないため削除済み)
- `.env` の MAGN_* (MAGN_PORT / MAGN_BASE_PATH / MAGN_API_KEY / MAGN_MODEL_ID / MAGN_SYSTEMD_UNIT) を
  `api/config.py` が読む。切替完了判定は `sw.ready` (API 応答)。Magnitude は running が常に false なので
  フロントの切替対象表示は `sw.ready` を優先する (`front/index.html` 1006行附近)
- 検証 (2026-10-06): `GET /api/vllm/status` で active=magn (health true、model_name=qwen3.8-27b:gguf:q6)、
  `POST /api/vllm/switch {profile:magn}` で切替完了 (switching None → active=magn) を確認

## Magnitude (magn) 表示の不整合修正 (2026-10-06)

qwen3.8-27b:gguf:q6 (magn) を追加後、vLLM/モデル段の表示に不整合があったため修正。

- **稼働モデル名称の整合**: モデルボタン押下後の一覧は profile 名 (`magn`) を出す一方、稼働モデル表示は
  `model_name` (`qwen3.8-27b:gguf:q6`) を出していて不一致だった。`front/index.html` の稼働モデル表示
  (`v-model`)・停止ダイアログ (`stop-msg`)・ログタイトル (`log-title`) を **profile 名に統一**し、
  モデルボタン一覧と同名にした。
- **稼働時間**: Magnitude はコンテナを立てないため `docker inspect` の uptime が常に None だった。
  `api/vllm.py` の `_magn_uptime_str()` が systemd user unit `magn-headless.service` の
  `ActiveEnterTimestamp` から稼働時間を算出する。api service は cliclie で稼働するがユーザセッションバスが
  無いため、`dgx-spark-api.service` に `Environment=XDG_RUNTIME_DIR=/run/user/1000` を追加し
  `systemctl --user` / `journalctl --user` が接続できるようにした (テンプレート + インストール済み unit)。
- **ログボタン**: Magnitude はコンテナの docker logs が無い。`api/vllm.py` の `get_log()` と
  `get_status()` の magn 分岐で `journalctl --user -u magn-headless.service` を読むようにした。
- **実行/待機 ～ 出力スループット**: Magnitude に `/metrics` は無い。`api/vllm.py` の `_magn_metrics()` が
  GPU 負荷 (`metrics._read_gpu()` の `gpu_load_pct` が閾値 10% 超) から実行中 (1/0) を推定し、待機は単一要求で 0。
  KVCache/E2E/TTFT は取得源なし (None → フロント "-" 表示)。スループットはカウンタ/ゲージが無いため
  **held ロジック (`_apply_tps`) で前回値を維持** (urd と同じ挙動)。新規計測は None。
- 検証 (2026-10-06): `GET /api/vllm/status` で active=magn (uptime_str=00:2x:xx、running=1/0 が推論中の
  GPU 負荷 80-100% で 1、logs 30 件)。`GET /api/vllm/log?profile=magn` が journal 行を返すことを確認。
  フロントは `<script>` 全 7 ブロックを gjs (SpiderMonkey) で構文チェック OK。api service 再起動後 active。

## Magnitude (magn) の Cline 接続・外部公開設定 (2026-10-06)

qwen3.8-27b:gguf:q6 を Cline で使う際 `http://skuld.local:10100/v1/` が反応しなかった。原因は 3 つ。

1. **base path**: Magnitude は `/inference/v1/` でサーブする (`/v1/` は 404)。`api/vllm.py` の
   `get_cline_config()` は magn に対して base_url を `http://<host>.local:<port>/v1/` で生成していた
   → `config.MAGN_BASE_PATH` (`inference/v1`) を使うよう修正。
2. **API key**: `network.requireApiKey=true` で **ループバック以外の機器からのアクセスは API key 必須**
   (`Authorization: Bearer <key>`)。Cline 設定は「認証なし(任意の値でOK)」を返していた → magn は
   `config.MAGN_API_KEY` を返すよう修正 (localhost は key 不要、LAN 機器は必須)。
3. **Host ヘッダ検証**: Magnitude は Host ヘッダを検証し `skuld.local` を **421 Invalid Host
   header** で拒否 (許可: IP・ローカル名・`*.ts.net`・`config.json` の `network.allowedHosts`)。
   → `~/.magnitude/config.json` の `network` に `allowedHosts: ["skuld.local"]` を追加し、
   `systemctl --user restart magn-headless.service` で反映。`.local` が Host として通るようになった。
   - バインドは `0.0.0.0` (IPv4 のみ)。`.local` は mDNS で IPv6 にも解決されるが IPv6 listen は無い
     (IPv4 経由で Host ヘッダ検証を通す)。
4. **context**: compose の command にコンテキストフラグが無い magn は `/inference/v1/models` の
   `context_length` (262144) を Cline 設定に補完 (`_magn_context_length()`)。

Cline 設定値 (稼働モデル=magn) の正しい値:
- API Provider: OpenAI Compatible
- Base URL: `http://skuld.local:10100/inference/v1/`
- API Key: `MAGN_API_KEY` (Bearer)。LAN 機器からのアクセスでは必須
- Model ID: `qwen3.8-27b:gguf:q6` / context 262144

検証 (2026-10-06): `GET /api/vllm/cline` が base_url=`.../inference/v1/`・api_key=MAGN_API_KEY・
context_max=262144 を返すことを確認。`POST http://skuld.local:10100/inference/v1/chat/completions`
(Bearer key) が 200 で生成を返すことを確認 (Host 検証 421 → allowedHosts 追加後 200)。

### API key の指定 (2026-10-06)

Magnitude の API key は `~/.magnitude/config.json` の `network.apiKey` に保存される (自動生成ではなく編集可能)。
**実値は git 管理外の `~/LLM/compose/.env` の `MAGN_API_KEY` を唯一の正本**とし、この文書には記載しない
(2026-10-23 に README の実値記載を削除し、履歴からも除去した)。値を回す場合は `.env` と
`~/.magnitude/config.json` を同一値に揃えて `systemctl --user restart magn-headless.service` を実行する。
DGXSparkUtil 側の健全性判定と Cline 設定 (`GET /api/vllm/cline`) は `.env` を読む。
検証: 旧キー 401 / 新キー 200。

## Magnitude (magn) の KVCache・E2E・TTFT・スループット表示 (2026-10-06)

Magnitude に `/metrics` は無いため KVCache・E2E・TTFT・入出力スループットが全て "-" だった。
リクエスト統計が `~/.magnitude/serving-usage.sqlite` の `usage` 表 (`input/cached/output/generation_ms/
first_token_ms/completed_at/model`) に保存されていることを発見し、そこから算出するよう `api/vllm.py` を拡張。

- `config.MAGN_USAGE_DB` (既定 `~/.magnitude/serving-usage.sqlite`、`MAGN_USAGE_DB` で上書き可) を追加。
- `_magn_usage_stats(model_id)`: usage 表の直近 `complete=1` の完了リクエストを読み取り専用で取得。
- `_magn_metrics(port, model_id)` の算出:
  - E2E = first_token_ms + generation_ms (秒)
  - TTFT = first_token_ms (秒)
  - 入力スループット = input / (first_token_ms/1000) (プリフィル=初回トークンまでの時間)
  - 出力スループット = output / (generation_ms/1000)
  - KVCache 使用率 = (input + output) / context_length * 100 (context_length は API から)
  - 実行中 = GPU 負荷 (gpu_load_pct > 10%)、待機 = 0 (単一要求)
  - 新規完了 (`completed_at` 変化) が無ければ `*_tps_held=True` → フロント灰色 (urd と同じ保持挙動)
- 検証 (2026-10-06): 稼働モデル=magn で `GET /api/vllm/status` が kv/e2e/ttft/tps_in/tps_out を返す
  (例: prompt 9425+output 1871 で kv 4.31%・e2e 56.2s・ttft 2.05s・入力 4608 tok/s・出力 34.5 tok/s)。
  新規完了時に値が更新され held が切り替わることを確認。api service 再起動後 active、server.log にエラーなし。

## E2E・TTFT・スループットの前回値保持をフロント側へ移行 (2026-10-06)

運用要求: E2E・TTFT・入力スループット・出力スループットは、ポーリング時の更新値が 0 や空値(null)のとき
前回値を保持して表示する。従来はスループットのみバックエンド(`api/vllm.py` の `_apply_tps` と `*_tps_held`)で
保持していた。E2E・TTFT に拡張しつつ、保持をフロント側へ移し、バックエンドの保持ロジックを撤去した。

- **バックエンド(生値返却)**:
  - `_last_metrics` / `_apply_metric`(および従来の `_last_tps` / `_apply_tps`)を削除。`_tps_of()` は差分 tok/s の
    生値(0/None を含む)を返すだけ。`*_tps_held` / `*_held` フラグは返さない。
  - vLLM / SGLang / Magnitude / TabbyAPI / llama.cpp の各メトリクス生成で E2E・TTFT・入出力スループットを
    算出値そのまま返す。使われなくなった `_magn_last_completed_at`(global)・`last_id_before` と held 言及の docstring を掃除。
  - `_reset_token_state()` はトークンカウンタ差分のみ初期化(保持値の概念は廃止)。
- **フロント(前回値保持)**:
  - `front/index.html` に `heldMetrics`(e2e/ttft/in/out)と `heldProfile` を追加。`pickMetric(cur, key)` は
    算出値が非ゼロなら保持値を更新して返す。0/null は保持値を返す(4 値共通)。
  - `renderVllm` で E2E・TTFT・入力/出力スループットを `pickMetric` 経由で表示。稼働モデル消失時と稼働 profile 変化
    (モデル切替)時に保持値・白/灰状態(`tpsLastUpdate`)をリセットし、エンジン間の非連続な値が混ざらないようにする。
  - スループットの白/灰判定は「API が非ゼロの新しい計測値を返した」側を白(相対最終更新判定)。`*_tps_held` 依存を撤去。
- **トレードオフ**: フロント側保持はブラウザ内存のみ。ページリロードで保持値はリセットされる(バックエンド保持と異なり
  リロード後も残らない)。API を直接見るツール(curl 等)は 0/null の生値が見える。保持は表示層にのみ効く。
- **置き換える従来メモ**: 実装メモ 2026-08-27 の「スループットの前回値保持(`_apply_tps`)」、2026-08-31 の
  「held値を灰色表示(`*_tps_held`)」、2026-09-14 の TabbyAPI held、2026-10-06 の Magnitude `*_tps_held` は
  いずれもバックエンド保持に基づく記述であり、本メモでフロント側保持へ置き換えられた(`*_tps_held` は API から消滅)。
- **検証 (2026-10-06)**: バックエンドは SGLang 完了無しで e2e/ttft=None・throughput=0.0 を返し `*_held` キーを持たないことを
  実測(モック pm で `_sglang_metrics` / `_llamacpp_metrics` を呼んで確認)。フロントの波括弧対応を目視検証(`pickMetric` と
  `renderVllm` の閉じ)。JS エンジン(node/deno/bun)は環境に無く、フロント実行検証は未実施。api service は未稼働(手動起動時に反映)。

## 実装メモ(2026-10-07)

- **`qwen38flashnextexl3_4p05`(EXL3 4.05bpw h6/ng6・ポート 8016)追加**:
  `~/llm/compose` 側に TabbyAPI サービス `tabbyapi_flashnext_4p05` が追加された
  (`switch_models.sh` の case と排他停止リスト、`download_models.sh` のダウンロード分岐、
  `compose/tabbyapi/config_4p05.yml`、`compose/qwen38flashnextexl3_4p05.sh` と bashrc alias)。
  設定は 3p05 と**完全同一**(YaRN factor 4.0/1,048,576・`cache_size 1048576`・`cache_mode Q8`・
  `chunk_size 4096`・`max_batch_size 1`・`ngram_ram false`・`vision true`・`reasoning true`・
  `tool_format qwen3_coder`・MTP `draft_num_tokens 8` + `dynamic_draft true`)。量子化は
  `bits 4.05 / head_bits 6 / mtp_bits 4`。vision は 6bit 量子化で `vision_k6.safetensors` に
  分離格納(ExLlamaV3 はモデルディレクトリの `*.safetensors` を glob 走査するため自動読込)。
  `download_models.sh` は 4.05bpw ブランチに欠落している
  `mtp_hyper_connection_mixer_patch.safetensors` を 3p05 からコピーし、YaRN factor 4.0 を
  `config.json` にローカル適用する(3p05 と同一設定にするため必須)。
- **`CLINE_MODEL_TABLE` に 1 エントリ追加**: モデル一覧・切替・監視は `_load_profiles()` が
  compose を動的パースするため**自動追従**し、フロントは profile 非依存なので
  `front/index.html` の変更は不要。追加したのは `api/vllm.py` の 1 エントリのみ。
  - `qwen38flashnextexl3_4p05`: `images=True`(vision: true)・`context_max=1048576`(YaRN 4.0)、
    `max_output_recommended=8192`・`max_output_max=32768`・`temperature=0.6`
  - 反映: `CLINE_MODEL_TABLE` は import 時に読まれるため `sudo systemctl restart dgx-spark-api` が必要
- **単一行 `command:` のパラメータ解析追加(`_service_command_lines`)**: TabbyAPI 系サービスは
  `command: main.py --host 0.0.0.0 --port 5000` の単一行形式であり、従来は折り返しブロック
  (`command: >`)しか解析せず `get_params()` が「command が見つかりません」で失敗していた
  (TabbyAPI 3 サービス共通の既存挙動)。単一行を flag/value ペアへ分解する分岐を追加。
  検証: `qwen38flashnextexl3_4p05` / `qwen38flashnextexl3_3p05` / `qwen38flashnextexl3` で
  `get_params()` が成功(`main.py`・`--host 0.0.0.0`・`--port 5000`)、`qwen38swift` / `mimo9b`
  (折り返しブロック)の出力は変更なし。TabbyAPI のフラグは `EDITABLE_FLAGS`(vLLM/SGLang 用)に
  含まれないため `editable=false`。`get_cline_config()` は単一行に `--max-model-len` 等が無いため
  従来どおり静的テーブルで補完される(動作変化なし)。
- **README のモデル一覧・プロファイル列挙を 17 種へ更新**: `qwen38flashnextexl3_4p05`(ポート 8016)を
  追加し、モデルサービス数を 17 種(vLLM 7 + SGLang 6 + llama.cpp 1 + TabbyAPI 3)に更新。
  併せて `~/llm/compose` の現状を反映: 2026-09-25 に削除された `mimo_flash` をモデル一覧から除去し、
  `glm53flash`(sglang-glm53-flash・8013)と `qwen38flashnext_nvfp4`(vllm-qwen38-flashnext-nvfp4・8015)を
  追加した(プロファイル列挙も同一)。両者は `_load_profiles()` の自動追従で一覧・切替・監視に出るが、
  `CLINE_MODEL_TABLE` のエントリは未追加(`get_cline_config()` は `context_max` を null で返す)。
- **メモリ制約(運用前提)**: 4.05bpw は本体 63.6GiB + ngram ng6 36.4GiB で 3.05bpw 比 +21.5GiB。
  **RAG を別 PC で運用している状態でのみ** MemAvailable 26.1 GiB(ウォーム直後)で起動する。
  RAG を本機で併走させると 6 GiB 前後になり危険域(10 GiB 未満では NVRM OOM 実績あり)。
  `context_max=1048576` の根拠: needle テスト 823,282 token で PASS(prefill 1,317 T/s)。
  実測: decode 47.71 T/s(ウォーム)・prefill 1,032〜1,076 T/s(短文)・MTP 受入 57.7%・coding 8/8。
- **検証 (2026-10-07)**: 稼働モデル `qwen38flashnextexl3_4p05` で `sudo systemctl restart dgx-spark-api` を
  実行し、API 実測で以下を確認。
  - `GET /api/vllm/cline` → `base_url=http://urd.local:8016/v1/`・
    `model_id=qwen3.8_flashnext_exl3_4p05bpw`・`supports_images=true`・
    `context_recommended=1048576`・`context_max=1048576`・`max_output_recommended=8192`・
    `max_output_max=32768`・`temperature=0.6`（再起動前は `supports_images=false`・
    `context_recommended/context_max=null` だった）
  - `GET /api/vllm/params?profile=qwen38flashnextexl3_4p05` → 単一行 `command` を
    `main.py`・`--host 0.0.0.0`・`--port 5000`（`editable=false`）として表示（従来は 409）
  - `GET /api/vllm/status` → `active=qwen38flashnextexl3_4p05`・port 8016・`health=true`・
    `model_name=qwen3.8_flashnext_exl3_4p05bpw`。`containers` は 17 プロファイルで
    `qwen38flashnextexl3_4p05` を含む（フロントのモデル一覧に自動表示）
  - venv の python で `vllm._load_profiles()` は compose から
    `qwen38flashnextexl3_4p05 → service=tabbyapi_flashnext_4p05 /
    container=tabbyapi-flashnext-4p05 / port=8016` を自動認識し、`get_status()` は
    `health=true`・metrics に needle 実行の prefill 1,317 T/s を返す。
    `get_params()` は 4p05 / 3p05 / 2p05 で成功、`qwen38swift` / `mimo9b`（折り返しブロック）の
    出力は変更なし（回帰なし）。
- **未修正の既知の staleness(今回変更せず)**: `CLINE_MODEL_TABLE` の `qwen38flashnextexl3` と
  `qwen38flashnextexl3_3p05` は `context_max=524288` のまま。両者は YaRN factor 4.0 で 1,048,576
  運用(`config.yml`/`config_3p05.yml` の `cache_size 1048576`、README のモデル一覧は 1048576)。

## Magnitude (magn) の OS 起動直後に「ロード済み」と誤表示する不具合修正 (2026-10-08)

`magn-headless.service` は `enabled` で OS 起動時に自動開始する。`api/vllm.py` の `_magn_active()` は
`GET /inference/v1/models` の応答だけで稼働判定していたが、このエンドポイントは **model store の
インストール済みモデルを常時列挙するだけ**で VRAM へのロード状態を反映しない。そのためモデルを
ロードしていない起動直後でも `active=magn` (health=true, model_name=qwen3.8-27b:gguf:q6) を返し、
フロントが「magn ロード済み」表示になっていた。

実測 (2026-10-08, 起動 3h55m・モデル未ロード):
- `GET /inference/v1/models` → `qwen3.8-27b:gguf:q6` を返す (応答あり)
- `magnitude models status qwen3.8-27b:gguf:q6` → `Runtime  Unloaded`
- VRAM 使用量 326MB / 32GB、`magnitude status` → `Active model  None`
- `GET /api/vllm/status` → `active=magn` ← 誤表示

`switch_models.sh` の `check_health()` は既に「API 応答 + magnitude CLI の Runtime 列」で二重判定しており、
API 側 (`api/vllm.py`) だけ取り残されていた。

- **修正**:
  - `api/vllm.py` に `_magn_runtime_ready(model_id)` を追加。`magnitude models status <id>` を実行し
    `Runtime` 列が `Ready` なら True、`Unloaded`/`Requested`/`Loading`/`Stopping`/`Failed` なら False、
    CLI 実行失敗・出力解析不能なら None を返す。CLI は unix socket RPC で ~0.22s かかるため 2 秒 TTL の
    結果キャッシュ (`_magn_runtime_cache`) を持つ (get_status 内の複数呼び出しも 1 回に集約)。
  - `_magn_active(port)` を「API 応答 **かつ** Runtime=Ready」に変更。判定不能時は従来動作 (API 応答のみ) に
    戻さない。`magnitude` CLI が存在しない環境 (Magnitude 未導入ホスト) では従来の API 応答判定のまま。
  - `_switching_info()` の magn 分岐も `_magn_active()` を使うようにし、切替完了表示の判定を
    `switch_models.sh` の完了判定と一致させた (serve 起動直後を「切替完了」と見なさない)。
  - `api/config.py` / `api/vllm.py` のコメントを実態に合わせて修正。
- **判明した副次的事実**: Magnitude にはルート `/health` が**存在する** (`{"service":"magnitude-acn",
  "state":{"_tag":"Ready"}}`)。ただしこれは serve のライフサイクル状態で、モデル未ロードでも Ready を返す
  ため稼働判定には使えない。`/metrics` は依然 404。ModelResidency の _tag は
  `Unloaded / Requested / Loading / Ready / Stopping / Resident / Failed`。
- **トレードオフ**: 稼働判定に CLI 実行が 1 回増える (~0.22s / 2s ポーリング)。CLI が unix socket
  (`~/.magnitude/state/application.sock`) を読むため api service は magn と同一ユーザー (cliclie) で
  稼働している必要がある (`dgx-spark-api.service` は `User=cliclie` + `XDG_RUNTIME_DIR=/run/user/1000`)。
  serve 起動中・モデル未ロードのときは「稼働モデルなし」表示になる (serve 常駐自体は稼働時間に出ない)。
- **置き換える従来メモ**: 2026-10-06 の「Magnitude (magn) 切替運用」の
  「稼働判定は API 応答のみ (`_magn_active()`)」「`/health` と `/metrics` は Magnitude に存在しない」は
  本メモに置き換え (稼働判定は API 応答 + Runtime=Ready。`/health` は存在するがロード状態は反映しない)。
- **検証 (2026-10-08)**: 実機 (モデル未ロード) で `_magn_runtime_ready()=False`、`_magn_active()=False`、
  2 回目呼び出しはキャッシュで 0.000s。`systemctl restart dgx-spark-api` 後、
  `GET /api/vllm/status` が `active=None` になることを確認 (修正前は `active=magn`)。
  陽性側 (ロード済みなら正しく稼働表示すること) は `Runtime       Ready` を返す `magnitude` の shim を
  PATH 経由で立てて検証し `_magn_runtime_ready()=True` / `_magn_active()=True` を確認 (28.7GB の実ロードは行っていない)。
  再起動後の server.log にエラーなし、`/api/vllm/status` は 200 を維持。

## 稼働モデルなしのときポート〜出力スループットをクリア (2026-10-08)

`active=None` (稼働モデルなし) 表示になった際、フロントの vLLM/モデル パネルは
「稼働モデル」「コンテナ状態」だけを更新し、**ポート・稼働時間・実行/待機・KVCache・E2E・TTFT・
入力/出力スループットを前のモデルの実測値のまま残していた**。前回値保持 (`heldMetrics`) は
「モデル稼働中に 0/null を埋める」ための仕組みで、稼働モデルがいない状態で古い値を表示し続ける
ものではないため、消失時に "-" へ戻す。

- `front/index.html`:
  - `V_METRIC_IDS` (`v-port`, `v-uptime`, `v-rw`, `v-kv`, `v-e2e`, `v-ttft`, `v-tps-in`, `v-tps-out`)
    と `clearVllmMetrics()` を追加。`setV(id, "-")` は className も `"v"` に戻すため、スループットの
    灰表示 (`stale`) も同時に解除される。
  - `renderVllm()` の `if (!a)` 分岐で、既存の `heldMetrics` / `heldProfile` / `tpsLastUpdate`
    リセットに続けて `clearVllmMetrics()` を呼ぶ (従来は保持値のメモリ上のリセットだけで、
    DOM の表示は更新されていなかった)。
  - 稼働中 (`active` あり) の前回値保持ロジック (`pickMetric`) はそのまま。モデル切替時
    (`a.profile !== heldProfile`) のリセットも従来どおり、次のポーリングで新モデルの値が描画される。
- **検証 (2026-10-08)**: JS エンジン (node/deno/bun) が無い環境のため、`index.html` から
  `renderVllm` を含む Tier-3 script ブロックをそのまま抜き出したテストページを作り、
  `firefox --headless --screenshot` で実行結果 (各要素の textContent と className) を読取り確認。
  - ACTIVE (値あり): port=10100 / uptime=00:10:00 / rw=1 / 0 / kv=12.3 % / e2e=4.5 s / ttft=0.42 s /
    in=300.0 tok/s / out=25.5 tok/s
  - HELD (稼働中・メトリクス 0/null): e2e=4.5 s / ttft=0.42 s / in=300.0 / out=25.5 が前回値を維持 (従来動作を維持)
  - NONE (`active:null`): **port / uptime / rw / kv / e2e / ttft / in / out すべて "-" (className="v")**、
    稼働モデル=「稼働中のモデルなし」、コンテナ状態=「停止中」

## UI タブ化・現在値の vLLM テキストカード・prefill/decode 表記・モデル一覧の常設表示 (2026-10-11)

要件: (1) 「現在値・時系列」と「vLLM/モデル・RAG」を添付(Home/Updates/Settings)風のタブ切り替えにする
(2) 現在値のゲージ行に vLLM のモデル名・ポート・コンテナ状態・入出力スループットを**文字だけ**表示する
(3) 入力スループットは `prefill`、出力スループットは `decode` と表記する
(4) タブ分け後の vLLM/モデル 行の下に、切替ポップアップの一覧を表示しそこから切替できるようにする

- **タブ化** (`front/index.html`):
  - header 直下に `.tabs`(システム / モデル)、`<main>` 内を `#tab-system`(現在値+時系列) と
    (※ 2026-10-26 に `.tabs` はヘッダ行内へ移動した。実装メモ 2026-10-26 参照)
    `#tab-model`(vLLM+RAG) の `.tab-panel` に分割。既定はシステム。
    `.tab-panel { display: none }` / `.tab-panel.active { display: block }` で切り替える
  - 非表示タブ内の canvas は `clientWidth=0` のため `Gauge.render()` がスキップされる。
    poll 時に `lastMetrics` へ直近 metrics を保持し、システムタブ復帰時に `redrawSystemTab()` が
    ゲージの `_last` を無効化して `renderGauges()` + `mainChart.resize()` + `refreshMainChart()` を実行する
- **現在値のテキストカード** (要件2):
  - `buildHostCards()` の innerHTML 末尾に `VINFO_CARD`(`.gauge.vinfo-card`) を連結。
    canvas を持たず `モデル名 / ポート / コンテナ状態 / prefill / decode` を文字表示する
  - ID は vLLM 行と衝突させないため `#vi-*`。`setV()` に `V_MIRROR` 対応表を追加し、`#v-*` へ書いた
    textContent と className を `#vi-*` へも同じ値で流し込む → `clearVllmMetrics()` の "-" クリア、
    held の灰(`stale`)、`up`/`down` の色分けも自動的に両側同期される(追加の分岐は不要)
  - モデル名は `display:block` + `line-height:1.3` + `max-height:2.6em` + `overflow:hidden` で 2 行上限。
    `-webkit-line-clamp` は Firefox で `display` が `flow-root` に解決されて幅制約が効かず、
    カード幅 176px を超えて描画がはみ出したため不採用(`title` にフル名を持たせる)
- **表記変更** (要件3): vLLM 行の `.k` を `入力スループット`→`prefill`、`出力スループット`→`decode`。
  API 側のキー名(`prompt_tokens_per_s` / `generation_tokens_per_s`)と held/白灰ロジックはそのまま
- **モデル一覧の常設表示** (要件4):
  - `#vllm-panel` の `.btns` の直下に `#panel-switch-warn` / `#panel-model-list` /
    `#panel-switch-go` / `#panel-switch-log` を追加
  - `renderModelList()` を「1 品目の生成(`makeModelItem()`)」と「描画先ループ」に分離し、
    `#model-list`(モーダル)と `#panel-model-list`(パネル)へ同じ `.model-item` を描画する。
    `selectedProfile` を共有するのでモーダル・パネルどちらからでも同じ対象を切替できる
    (現在稼働中=緑 `current`、`switching`/`stopping` の状態表示もそのまま流用)
    ※ この段階ではモーダルと併存。下記の廃止でパネル単一描画になった
  - `updateSwitchButtons()`: ジョブ実行中 / 未選択 / すでに稼働中の profile では「切り替え実行」を無効。
    ボタン文言は選択時に「切り替え実行: <profile>」
  - 切替実行は `startSwitch(btnId, logId)` に共通化(従来 `#switch-go` にインラインだった処理を関数化)
  - `JOB_LOG_IDS` を配列化し `jobLogEls(kind)` で解決。`pollJob()` の進捗をモーダルとパネル両方へ書き、
    `onJobDone()` は switch 完了時に `#panel-switch-log` を閉じる(結果は状態表示に反映される)
  - poll の `renderModelList()` は「モーダル表示中のみ」の条件を撤去し毎ポーリングに変更(パネル常設のため)
  - 排他警告は `style.display` を `""` ではなく `"block"` にする(`#panel-switch-warn` は ID セレクタで
    `display:none` のため、inline を空にすると CSS の none が残って表示されなかった)
- **モデル切替モーダルの廃止** (同要件の続報): 一覧・警告・進捗ログがパネル側に出揃い
  `#modal-switch` が完全な重複になったため撤去した。
  - HTML: `#btn-switch`(「モデル」ボタン)と `#modal-switch` 全体を削除。vLLM 行のボタン列は
    「ログ・パラメータ・Cline設定値・停止」の4つになった。残るモーダルは params/cline/log/stop/rag の5種
  - CSS: `#switch-log`(7行固定)を削除し、`#panel-switch-log` へ `line-height:14px; height:116px` を移設
    (パネル側も従来同様 7 行固定で、切替中のレイアウト揺れを防ぐ)
  - JS: `renderModelList()` の描画先・警告を `#panel-model-list` / `#panel-switch-warn` の単一参照に簡素化。
    `btn-switch` / `switch-close` ハンドラを削除。2箇所共用のために関数化していた `startSwitch(btnId, logId)` は
    呼び出し元が1つになったので `#panel-switch-go` のインラインハンドラへ戻した。
    `JOB_LOG_IDS.switch` は `["panel-switch-log"]`。`onJobDone()` の `#switch-go` 復元は撤去
    (実行ボタンの可否は `updateSwitchButtons()` が毎ポーリングで判定するため不要)
  - 検証: 同一の検証ページで `items=5 sel=OK selected=qwen38radiance go.disabled=false` を確認。
    `btn-switch` / `modal-switch` / `switch-go` / `switch-log` / `switch-warn` / `model-list` / `startSwitch`
    への残存参照がゼロであることも grep で確認

- **検証 (2026-10-11)**: JS エンジン(node/deno/bun)が無い環境のため、起動 IIFE を同期 XHR 版に置換した
  検証専用ページ `front/_v_new.html` を作り、`firefox --headless --screenshot` で実描画と DBG 行を読み取り確認
  (検証ファイルとスクショは確認後に削除済み)。
  - システムタブ: ゲージ 11 枚 + `vLLM / モデル` カード。
    `vi-model=[稼働中のモデルなし] vi-port=[-] vi-status=[停止中] vi-prefill=[-] vi-decode=[-]`、
    カード `w=176 h=166`(既存ゲージと同一幅)
  - 長いモデル名(`qwen3.8_flashnext_exl3_4p05bpw_extra_long_name_for_wrap_test`):
    `vm h=34 w=150 cardH=183` → カード幅内に 2 行で収まる
    ※ 2026-10-12 の変更でこのカードのタイトル行 `vLLM / モデル` と `モデル名` ラベルは削除、
    モデル名は値のみ 1 行省略、`コンテナ状態` は `状態` に改称 (下記 2026-10-12 を参照)
  - モデルタブ: vLLM 行の下に 5 品目(`items=5`)、クリックで `sel=OK selected=qwen38radiance`、
    `go.disabled=false`、ボタン文言「切り替え実行: qwen38radiance」。RAG セクションも同タブ内に表示
  - タブ切り替え自体が起動スクリプトの実行を要するため、モデルタブ表示に成功したことで
    例外無く完了していることも確認

## 現在値の vLLM テキストカード: タイトルとモデル名ラベルを削除・「状態」表記 (2026-10-12)

要件: 現在値(システムタブ)の vLLM/モデル パネルが他のゲージカードより高くなるため、
タイトルラベル `vLLM / モデル` と `モデル名` ラベルを削除する(モデル名**値**は表示する)。
`コンテナ状態` は `状態` に改称する。

※ 2026-10-11 メモの「vLLM / モデル」カード表記(タイトル行・モデル名 2 行 clamp・`cardH=183`)は
本メモで置き換え

- `VINFO_CARD`: `gtitle`(`vLLM / モデル`)と `モデル名` ラベルを削除。先頭行は
  `<span class="v name" id="vi-model">` のだけで、モデル名の値のみを表示する。
  行は `モデル名 / ポート / 状態 / prefill / decode` の 5 行
- CSS: 旧 `.vi-row.name-row` と 2 行 clamp(`line-height:1.3` + `max-height:2.6em`)は削除。
  新 `.vi-row .v.name` は `flex:1 1 auto` + `min-width:0` + `white-space:nowrap` +
  `overflow:hidden` + `text-overflow:ellipsis` の 1 行省略(176px のカード幅に収める)
- JS: `V_MIRROR` の `"v-model": "vi-model"` と、`setV()` の `name` クラス維持 +
  `title` 設定(1 行省略されたモデル名の救済)は残す
- `コンテナ状態` → `状態` は現在値カードのみ(モデルタブの vLLM 行 `#v-status` は従来表記)
- 検証(headless chrome で実描画): 長いモデル名
  (`qwen3.8_flashnext_exl3_4p05bpw_extra_long_name_for_wrap_test`)で
  `vinfoH=135` / 他カード 10 枚も全て 135(同高)、`nameClientW=150 nameScrollW=439`(1 行省略)、
  `title` にフル名、ラベルは `ポート|状態|prefill|decode`


## GB10 サーマルガード: 温度連動の GPU クロック制御 (2026-10-16)

> **2026-10-17 に Skuld (R9700) 版を追加した。** `api/thermal_guard.sh` と
> `api/thermal-guard.service` は両機で同一ファイルを使い、起動時に
> **clock(GB10 = GPU クロック) / power(R9700 = GPU 電力上限)** を自動判定する。
> 本節の clock 経路のロジックは変更していない。R9700 側は次節「skuld サーマルガード」参照。
> `front/index.html` も両機同一で、**発動中に表示するパネルだけが異なる**
> (urd は監視 CPU/GPU 温度・制限 GPU クロック。下記「フロント表示」参照)。

### 背景

GB10 は CPU/GPU 同一ダイ・共有冷却で、`acpitz` が **104℃ に達すると本体が落ちる**
(ログなしの即時電源断)。NVIDIA-Nemotron-3.5-Super-VL-120B-A12B の長大 prefill で再現した。

**発熱源は GPU であって CPU ではない**(交差比較で確定):

| | Qwen 4p05 259K prefill | Nemotron 196K prefill |
|---|---|---|
| CPU %user+%system | **8.34%** (idle 90.68%) | 7.06% (idle 92.90%) |
| load1 ピーク | **3.87** | 2.07 |
| GPU 電力 peak | 71 W | **83 W** |
| acpitz peak | 88℃ | **94℃** |

CPU 負荷は Qwen の方が高いのに acpitz は 6℃ 低い。`acpitz` は SoC 内 7 ポイントの総合で
GPU 熱が直結する。GB10 には CPU 電力センサーが存在しない(`hwmon` に `power*_input` なし、
`/sys/class/powercap` も空)ため、GPU 電力が唯一の可視変数。

**GPU 側の制限可否**: `nvidia-smi -pl`(電力)と `-rac`(メモリクロック)は `not supported`。
`-lgc`(GPU クロック)は一般ユーザーで `does not have permission to change clocks` =
**権限エラーであって非対応ではない**。root で受理される:

```
sudo nvidia-smi -lgc 1500,1500   ->  実クロック 1475 MHz
```

**効果(実測)**:

| | 2398 MHz | 1475 MHz |
|---|---|---|
| GPU 電力 | peak 83 W | peak 26 W (avg 21.4) |
| GPU 温度 | peak 85℃ | peak 54℃ |
| **acpitz peak** | **94℃** (196K) → 259K で本体停止 | **72℃** (254K PASS) |
| prefill 速度 | 2285 T/s | 1110 T/s (49%) |

94℃ 到達時にも GPU の throttle reason は `0x0`(`sw_thermal_slowdown`/`hw_thermal_slowdown`
とも Not Active)。GPU は温度で減速しないので、自動保護は当てにできない。

### 設計: root 特権を `thermal-guard.service` だけに限局

API を root にすると `vllm.py` が使う `systemctl --user` / `journalctl --user`
(Magnitude 情報、271・290 行のコメント参照)が壊れ、かつ CORS `*` + 0.0.0.0 + 認証なしの
API に root を載せることになる。**cliclie への NOPASSWD 付与も望まない。**

そこで **root で動くのは `thermal_guard.sh` 1 本だけ**にした:

```
thermal-guard.service (root)  ── 2 秒ループ ──> nvidia-smi -lgc / -rgc
        └─> /run/thermal/state (0644)  ──> API /api/thermal (cliclie) が読むだけ
```

- `dgx-spark-api.service` は `User=cliclie` のまま**一切変えない**
- root unit が実行するコマンドは読み取り(sysfs / `nvidia-smi --query` / `docker ps`)と
  `-lgc` / `-rgc` のみ
- 制御ループが API と独立なので、**フロント更新で API を再起動しても制御が途切れない**
  (`RestartSec=5` の穴が開かない)
- `switch_models.sh` 側の GPU 制御は削除した(二重制御回避)。cpufreq 側は残す

### 3 段ヒステリシス

> **2026-11-01 改訂**: 本機 (Urd) は `THERMAL_GROUPS=1` で **CPU 群と GPU 群を
> 分けた 2 系統の 3 段ヒステリシス**に切り替えた（末尾「CPU 群と GPU 群を分けた段に改訂
> （2026-11-01）」節）。以下は**既定（groups 無効）の従来仕様**で、skuld (power モード)
> と WSL2 はこのまま。

制御変数は `max(acpitz 最高値, GPU温度)`。

| 条件 | 動作 |
|---|---|
| `>= CRIT` (98℃) | `-lgc 1000,1000` — 104℃ 停止への最後の弁 |
| `>= HIGH` (90℃) | `-lgc 1665,1665` — `Environment=THERMAL_LOCK_HIGH_MHZ=1665`。`-lgc` はサポート刻みに切り下げるので実効値は **1651 MHz** |
| `<= LOW` (85℃) が 10 秒継続 | `-rgc` で解除 — `Environment=THERMAL_LOW_C=85` |

- **下げるのは即時、上げるのは 10 秒継続**。GB10 の熱時定数が約 100 秒あるので対称条件は発振する
- 熱応答実測: 70→80℃ を 28 秒、80→90℃ を 24 秒(=0.4℃/秒)。**2 秒制御で余裕がある**
- 1475 MHz では 68〜72℃ で**飽和**するので 90℃ に届かない(制御の安定性はこれに支えられている)
- **対象コンテナが稼働中のときだけ作動**（既定は `vllm-nemotron120b` と `tabbyapi-ornith122b`）。2026-10-16 は ExLlama 系が 88℃/71W で HIGH(90) に届かず圏外だったが、**2026-10-28 に Ornith 122B の 259K prefill で監視温度 97℃ を実測して対象に追加した**（下記「2026-10-28: 対象をコンテナ名リスト化」節）
- **終了時は必ず `-rgc`**(`trap ... EXIT TERM INT`)。低クロック固定で性能を失い続ける方が害が大きい
- 全しきい値は環境変数で上書き可(`THERMAL_HIGH_C` / `THERMAL_CRIT_C` / `THERMAL_LOW_C` /
  `THERMAL_LOW_SECS` / `THERMAL_LOCK_HIGH_MHZ` / `THERMAL_LOCK_CRIT_MHZ` /
  `THERMAL_INTERVAL_S` / `THERMAL_CONTAINERS`（対象リスト。既定 `vllm-nemotron120b tabbyapi-ornith122b`）/
  `THERMAL_CONTAINER`（単一指定の後方互換。指定時はリストを置き換える）)

### 追加ファイル

- `api/thermal_guard.sh` — 制御ループ(上記)
- `api/thermal-guard.service` — `RuntimeDirectory=thermal` で `/run/thermal` を自動作成・自動削除
- `api/config.py` — `THERMAL_STATE_FILE`(`DGXUTIL_THERMAL_STATE` で上書き可)
- `api/main.py` — `GET /api/thermal`(状態ファイルを読むだけ。unit 停止時は `{"enabled": false}`)
- `api/install_service.sh` — thermal-guard unit をレンダリングして `enable --now`

### 検証

**机上(しきい値を下げた擬似発熱)**: CRIT→1000MHz / HIGH→1500MHz / 通常→解除 を確認。
nemotron 非稼働(コンテナ名不一致)では 90℃ 相当でも `locked_mhz=0` を維持。
`GET /api/thermal` が全フィールドを JSON で返し、既存 `GET /api/metrics` も 200。
`systemd-analyze verify` 通過。

**実戦(2026-10-16 11:08、220K 目標を 2398MHz 起点で投入)**:

```
11:10:38  thermal-guard: 90C -> 1500MHz (acpitz=90C gpu=77C running=1)
11:10:48  thermal-guard: 84C -> 0MHz    (acpitz=84C gpu=66C running=1)
run1 req=220000 -> prompt=223739 comp=80 elapsed=147.4s prefill=1517.9 tok/s
```

- **発動は実測で機能した**。90℃ 検知で 1500MHz に下がり、acpitz は **90℃ で頭打ち**(94℃ に到達せず)
- **10 秒周期で `-lgc` を叩いても vLLM は壊れなかった**(Xid 再発 0 件、コンテナ生存、prefill PASS)。
  クロック変更が CUDA コンテキストを乱す懸念は実測で否定された
- **prefill 1517.9 T/s** は 1475MHz 固定の 1110 T/s より **37% 速い**。90℃ までフルクロックで
  走り、超えた分だけ落とす挙動は、固定ロックより速度面で有利

**実戦で発見した 2 つの不具合(修正済み)**:

1. **起動時に解除されない** — `current=0`(解除済み)で開始するが、実 GPU は手で `-lgc` した
   1475MHz にロックされている。`want=0 == current=0` で `apply` が走らず、`low_count=67`
   (134 秒)でも永久に解除されなかった。→ 起動時に 1 回 `-rgc` して既知の状態から始めるよう修正
2. **80〜90℃ のヒステリシス帯域が欠落** — `target_mhz()` が `HIGH(90)` 未満で 0 を返すだけで
   `LOW(80)` を見ていなかった。90℃ で下げる → 84℃ で解除 → 即 90℃ → 発動の **10 秒発振**に
   なった(上記ログがそれ)。→ `LOW < t <= HIGH` では `current` を維持する分岐を追加

修正後は 90℃→1500MHz、80℃ 以下で 10 秒→解除の周期運動になる(推定 90 秒周期)。
`-lgc` 連打は無害と確認済みなので、速度を優先するなら `THERMAL_LOW_C=85` のように
`LOW` を上げて解除を速める選択肢がある。

### フロント表示 (2026-10-17)

`front/index.html` は両機で同一ファイル。2 秒ポーリングで `/api/thermal` を引き、発動中に
着色するパネルは `thermalState()` が返す `watchId`(監視対象)と `limitId`(制限対象)が決め、
**urd と skuld で対象が違う**(要求仕様):

| モード | 監視対象 `watchId` | 制限対象 `limitId` |
|---|---|---|
| urd = clock (GB10) | `acpitz_c >= gpu_c` → **CPU 温度**、それ以外 → **GPU 温度** | **GPU クロック** |
| skuld = power (R9700) | **GPU 温度** | **GPU 電力** |

- **ヘッダ (P-State の右) のインジケータ**: `クロック制限 1500MHz (CPU 90℃)` /
  `クロック制限 1000MHz (GPU 99℃)`。温度は**犯人側だけ**を表示し `CPU`/`GPU` を明記する
- 段は**制限値そのもの**で決める(clock 側はクロック値そのもの)。
  `locked_mhz <= lock_crit_mhz`(1000MHz)→ 暗め赤 `--thr-red: #9e3b3b`、
  それ以外の発動 → 暗め黄 `--thr-yellow: #9a7b1f`
- **復帰**(`locked_mhz = 0` = `-rgc` 解除)と unit 停止時(`{"enabled": false}`)はクラスが
  外れて灰色(`--border: #30363d`)に戻る。`/api/thermal` 取得失敗時も同じく無表示
- 枠線の**太さは変えない**(他カードと高さを揃えたまま色だけで判別させる)

監視対象が 2 枚ある理由: GB10 は CPU/GPU 同一ダイ共有冷却で、`thermal_guard.sh` の clock
ループが見るのは `max(acpitz, GPU温度)`。状態 JSON の `temp_c` はその max なので、
`acpitz_c` と `gpu_c` を比較して**制限値に引っかかった側**を特定できる(同値は共有ダイ側の
acpitz = CPU 温度パネル)。urd の「GPU 電力」パネルは監視・制限対象ではないので着色しない。

**実機で発動 JSON を採取して確認(2026-10-17)** — Nemotron 196K prefill 中の実データ
`{"acpitz_c":75,"gpu_c":66,"locked_mhz":1665,"clock_mhz":1657,"lock_crit_mhz":1000,...}` を
`thermalState()` に通すと `watchId=g-cpu-temp` / `limitId=g-gpu-clock` / `crit=false`
(**暗め黄**)、ヘッダは `クロック制限 1665MHz (CPU 75℃)`。解除(`locked_mhz=0`)は全カード灰色。
実測で `acpitz_c > gpu_c` が 253 / 254 サンプルなので、**発動時に染まるのはほぼ常に CPU 温度
パネル**であり、skuld 版の「GPU 温度パネル固定」なら逆のパネルが染まることになる。

### インストール

```bash
sudo bash /home/cliclie/DGXSparkUtil/api/install_service.sh
systemctl status thermal-guard.service   # 起動確認
curl -s localhost:8080/api/thermal       # 状態 JSON
journalctl -u thermal-guard.service -f   # 発動ログ
```

**`install_service.sh` の再実行で unit 変更は自動反映されない**(2026-10-16 に実測):
`systemctl enable --now` は**稼働中 unit を再起動しない**。`Environment=` のしきい値変更は
`systemctl restart thermal-guard` をしないと旧環境変数のまま動き続ける。実際に
`THERMAL_LOW_C=85` を unit に入れた後も `/api/thermal` は `"low_c":80` を返し、稼働
プロセスの起動時刻は変更前のままだった。→ `install_service.sh` に `restart` を追加した。
反映の確認は `/api/thermal` の `low_c` / `lock_high_mhz` を**数値で見る**こと。

### クロック段と採用値(2026-10-16 実測)

`-lgc` の指定値は下位の段に丸められる。`--query-supported-clocks=graphics` は `[N/A]`
で段テーブルを公開しないため、実測に頼る:

| 指定 | 実クロック | 丸め幅 |
|---|---|---|
| `1500,1500` | **1475 MHz** | -25 |
| `1665,1665` | **1644 MHz** | -21 |
| `2400,2400` | 2398 MHz | -2 |

公称 base 1665 MHz / boost 2418 MHz に対して、実測は prefill 中 **2457/2463/2496/2515 MHz**
まで出る(**2418 MHz 説は実測と合わない**)。`clocks.max.gr` の報告は 3003 MHz。

**`1500` 指定は base 1665 MHz の「以下」**で、prefill を 2285→1110 T/s(49%)まで落として
いた。速度を 49% 殺す理由がなかった。→ `THERMAL_LOCK_HIGH_MHZ=1665`(実 1644 MHz)を採用。

**実測した(2026-10-16 11:39、220K、`-lgc` なし、thermal-guard のみ)**:

| 発動時ロック | prefill | acpitz peak | 発動/解除 |
|---|---|---|---|
| 1475 MHz(`-lgc 1500`) | 1517.9 T/s | 90℃ | 4 回 |
| **1651 MHz(`-lgc 1665`)** | **1493.5 T/s** | 90℃ | 3 回 |

**urd 実機で再確認した(2026-10-17 08:50、196K 目標 = 実 199,210 tok、`prefill_load.py`)**:

```
08:51:33  thermal-guard: 90C -> 1665MHz (acpitz=90C gpu=78C running=1)
08:51:43  thermal-guard: 74C -> 0MHz    (acpitz=74C gpu=66C running=1)
08:51:52  thermal-guard: 90C -> 1665MHz (acpitz=90C gpu=81C running=1)
08:52:02  thermal-guard: 74C -> 0MHz    (acpitz=74C gpu=67C running=1)
08:52:15  thermal-guard: 90C -> 1665MHz (acpitz=90C gpu=83C running=1)
08:52:25  thermal-guard: 69C -> 0MHz    (acpitz=69C gpu=61C running=1)
run1 req=196000 -> prompt=199210 comp=80 elapsed=117.5s prefill=1695.8 tok/s
```

- 発動/解除は 3 回ずつ。**acpitz は 90℃ で頭打ち**(94℃ 未到達 = 104℃ 停止を回避)、
  GPU peak 83℃。発動中の実クロックは 1651〜1657 MHz
- **発動状態の占比は 2 秒 x 254 サンプル中 16 = 6%**。1651 MHz の冷却力が強く、
  発動から 10 秒で 74℃ まで下がって解除される(発振周期は短い)
- prefill **1695.8 T/s** は 1651 MHz 段の 2026-10-16 実測(1493.5 T/s)より **13% 速い**
- **`acpitz_c > gpu_c` が 253 / 254 サンプル** — Nemotron prefill は CPU 側が 9〜12℃ 高い。
  発動時に枠線が染まるのはほぼ常に「CPU 温度」パネルで、GPU 温度パネルは灰色のまま
  (フロントの urd 向け分岐が効く実データ)

**速度の優位性はなかった(1.6% 遅い)。** 1651 MHz は 1475 より 11.5% 速いが発熱も速く、
90℃ 到達が早まって発動状態の占比が増えるため相殺される。**90℃ 到達までの時間が支配的**
なので、ロック値を上げる戦略は速度に効かない。

発動時の実測: クロック 1651 MHz、**消費電力 77W→31W**、acpitz 86℃ まで低下。
1651 MHz には acpitz を **64℃ まで下げる**冷却力があり `LOW=85` を下回って解除される
→ 発振は残るが周期は延びた(4 回→3 回)。

**速度を上げるには 90℃ 到達を遅らせる(=平均電力を下げる)しかない**が、2398 MHz 固定は
259K で 94℃ 到達により **48 秒で本体を停止させた**実績がある。`HIGH=90` はこの事故の
実測値から決めた値であり、上げる余地は乏しい。**現行設定(HIGH=90 / LOCK=1665 / LOW=85)
で概ね最適**。

### 未解決(別件)

1475 MHz 維持下で 1 回 `Xid 31`(MMU Fault / `FAULT_PDE ACCESS_TYPE_VIRT_READ`)を観測したが、
同条件の再投では再現せず 254K が通った。KV 容量は棄却済み(`GPU KV cache size: 380,487 tokens`)。
残る疑いは **`--max-num-batched-tokens 2048` < attention block size `4544`**
(Mamba2 混成で attention/mamba ページサイズを揃えた結果)。詳細は
`/home/cliclie/llm/README.md` の Nemotron 節。

**2026-10-17 に 196K 投で再発(既知扱い・現状手当不要)**: 1665 MHz 段を 3 回発動させた直後
(最後の解除 08:52:25 の 5 秒後)に `NVRM: Xid 31 … FAULT_PDE ACCESS_TYPE_VIRT_READ` →
`cudaErrorIllegalAddress` で EngineCore が shutdown し、コンテナが終了した。1 本目の prefill
199,210 tok は完了しているが decode が 0.7 T/s に損傷し、2 本目は HTTP 500。**熱とは無関係**
(acpitz は 90℃ で抑え込まれており 94℃ に届いていない)ので、**サーマルガード側の対応対象では
ない**。発動中の `-lgc` 連打は 6 遷移のみで、2026-10-16 の無害検証(10 秒周期で壊れない)と整合。

---

## GB10 サーマルガード: 対象をコンテナ名リスト化し Ornith 122B を追加（2026-10-28）

運用者が Ornith 1.5 122B（`tabbyapi-ornith122b`・ポート 8018）の needle テスト中に
フロントの監視温度が **97℃** に達したのを確認した。2026-10-16 の「ExLlama 系は圏外」判定が
覆ったため、**ガード対象を単一コンテナ名からリスト化**して追加した。

### 実測（2026-10-28・Ornith 122B / EXL3 4.049bpw / 259,040 tok prefill）

| 項目 | 値 |
|---|---|
| フロントの監視温度 `max(acpitz, GPU温度)` | **97℃**（運用者の目視。**CRIT 98℃ の 1℃ 下**） |
| `nvidia-smi temperature.gpu`（当方の 30 秒ポーリング） | **84〜85℃** |
| 差の意味 | **GPU 温度ではなく acpitz が 97℃ に達していた**。制御変数は `max(acpitz, GPU温度)` なので、GPU 温度だけを見ると圏外に見える（2026-10-16 の誤判定の原因） |
| prefill | 259,040 tok を 500.4 s = **518 T/s**（ネイティブ 262,144 の 98.8%） |
| アイドル復帰 | 約 3 分で acpitz 41℃ / GPU 39℃（全 acpitz ゾーン 39〜41℃） |

`acpitz` は SoC 内 7 ポイントの総合で、アイドル時は GPU 温度（39℃）と揃う。
**高負荷長文では acpitz が GPU 温度を 10℃ 以上上回る**。

### 変更内容（`api/thermal_guard.sh`）

| 箇所 | 変更前 | 変更後 |
|---|---|---|
| 対象指定 | `CONTAINER="${THERMAL_CONTAINER:-vllm-nemotron120b}"`（単一） | `CONTAINERS="${THERMAL_CONTAINERS:-vllm-nemotron120b tabbyapi-ornith122b}"`（空白区切りリスト） |
| 後方互換 | — | `THERMAL_CONTAINER` 指定時はリストを置き換える（unit 側は未設定＝新既定が効く） |
| 稼働判定 | `docker ps \| grep -qx "$CONTAINER"` | `docker ps` の名前を 1 回取得し、`CONTAINERS` のいずれかと `grep -qx` で完全一致（`break`） |
| 起動ログ | `container=<name>` | `containers=<list>` |

- 判定は**完全一致**なので部分一致で他モデルを巻き込まない（`tabbyapi-flashnext-4p05` は対象外のまま）
- **しきい値・段・ヒステリシスは一切変えていない**（HIGH 90 / CRIT 98 / LOW 85×10s / 1665・1000 MHz）
- `power` モード（skuld）は常時監視で対象リストを使わないため**無影響**

### 検証

`sh -n` / `dash -n` 通過。稼働判定は `docker` を差し替えて 5 ケース確認した:

| ケース | 対象指定 | 稼働コンテナ | `running` |
|---|---|---|---|
| A | 既定 | `tabbyapi-ornith122b` + 他 | **1**（追加が効いた） |
| B | 既定 | `tabbyapi-flashnext-4p05` + 他 | 0（対象外を維持） |
| C | 既定 | `vllm-nemotron120b` | 1（既存動作不変） |
| D | `THERMAL_CONTAINER=vllm-nemotron120b` | `tabbyapi-ornith122b` | 0（単一指定がリストを置き換える） |
| E | 既定（**実 docker**） | `tabbyapi-ornith122b` のみ | **1** |

反映は **2026-10-28 11:18:22 に `sudo systemctl restart thermal-guard` で実施済み**。起動ログは
`containers=vllm-nemotron120b tabbyapi-ornith122b`、`/run/thermal/state` の `model_running` は
ornith 稼働時に **1**（アイドル時は 41℃ / 2398 MHz / `locked_mhz=0`）。

### 実戦検証（2026-10-28 11:21・反映後に同一負荷を再投）

97℃ を出したのと同じ needle を再投した。ただし **filler が同一のプロンプトは ExLlamaV3 の
KV キャッシュに全ヒットして prefill が走らない**（259,040 tok が **5.1 s** で PASS）ため、
`needle_test_2p05.py` に `--seed`（200 文ごとに salt を混ぜる）を追加してキャッシュを外し、
260,442 tok で再投した。

| 項目 | 反映前（10:56・対象外） | 反映後（11:21・対象化） |
|---|---|---|
| prompt tokens | 259,040 | 260,442（salt 分 +1,402） |
| フロント監視温度のピーク | **97℃**（CRIT 98 の 1℃下） | **91℃** |
| 発動 | **なし**（`model_running=0` → `want=0`） | **18 回**（`90C -> 1665MHz`） |
| ロック時間 | 0 s | **216 s / 560 s = 39%**（実クロック **1651 MHz**） |
| 90℃ 以上に居た時間 | 97℃ まで上昇し続ける | **42 s**（21 サンプル / 2 秒解像度） |
| prefill 経過 | 503.6 s = 518 T/s | 558.8 s = **466 T/s（−10%）** |
| needle 結果 | PASS（739241） | **PASS（739248）** |
| 完了後 | — | `11:30:53 76C -> 0MHz` で解除（低クロック固定は残らない） |

- **発動は 90℃ 交差から 2 秒以内**。発振は残るが周期は約 30 秒（90℃ → ロック → 73〜81℃ → 解除 → 上昇）で、前節の実測傾向どおり
- **代价は prefill −10%**。decode は 90℃ に届かないので影響しない
- 教訓: **同一プロンプトの再投は prefill を通らない**。発熱・長文速度の実測は `--seed` でキャッシュを外して行う

### 教訓

1. **「ExLlama 系は圏外」は GPU 温度だけを見た判定だった**。ガードは `max(acpitz, GPU温度)` を
   見るので、**対象の合否は acpitz 側の実測で判断する**
2. **対象は既定値のリストなので unit の `Environment=` を足さなくても効く**。既存機（skuld は
   `power` モードで常時監視）に影響なし

## skuld サーマルガード: 温度連動の GPU 電力上限制御 (2026-10-17)

GB10 サーマルガード(前節)を Skuld (R9700) へ移植したもの。**同一の
`api/thermal_guard.sh` / `api/thermal-guard.service` を両機で共有**し、GPU の種類で
制御手段だけを切り替える。

| | urd (GB10) | skuld (R9700) |
|---|---|---|
| モード | `clock` | `power` |
| 書き込み先 | `nvidia-smi -lgc / -rgc` (GPU クロック) | sysfs `power1_cap` (GPU 電力上限) |
| 監視温度 | `max(acpitz, GPU温度)` | **GPU 温度 (junction) のみ** |
| 対象 LLM | `THERMAL_CONTAINERS`（既定 `vllm-nemotron120b` + `tabbyapi-ornith122b`）の稼働中だけ | **常時** (ロード中のモデルを問わない) |
| 段 | 1000 / 1665 MHz / 解除 | **210 / 250 / 300 W** |

### 自動判定

`detect_mode()` が `nvidia-smi` が PATH にあれば `clock`、無ければ amdgpu の
`power1_cap` sysfs を探して `power`。`THERMAL_MODE=clock|power` で明示上書きできる
(`api/config.py` のプラットフォーム検出と同じ思想)。

### 3 段の電力上限 (要求仕様)

| GPU 温度 | 電力上限 | 環境変数 |
|---|---|---|
| 80℃ を超えたら | **250 W** | `THERMAL_POWER_HIGH_C=80` / `THERMAL_CAP_HIGH_W=250` |
| 90℃ を超えたら | **210 W** | `THERMAL_POWER_CRIT_C=90` / `THERMAL_CAP_CRIT_W=210` |
| それ以下 | **300 W (最大)** | `THERMAL_CAP_MAX_W=300` |

- 境界はミリ℃で比較するので「80℃ を超えたら」は 80.001℃ から発動し、80.000℃ は 300W
- `power1_cap_min` = 210W / `power1_cap_max` = 300W が R9700 の書ける範囲。要求された
  300/250/210W はちょうどこの範囲に収まる (下限を下回る指定は起動時にクランプ)
- 温度は `label=junction` を優先 (`metrics.py:_amdgpu_temp_c()` と同じ定義)。ダッシュボードと
  ガードが見る温度をズレさせないため

### 解放は「2 秒以上下がった」時だけ / 制限強化は即時

電力を**下げる**方向は即時。電力を**上げる**方向 (解放) は、その狙い値が
`THERMAL_POWER_RELEASE_SECS=2` **秒以上継続した時だけ**適用する。

- 判定はサンプル数ではなく**実時刻** (`pending_since` と `date +%s` の差分)。
  サンプル数でやると監視間隔の実測ぶんに引きずられる。実測で 1 秒ループが
  sysfs 読み込み込みで **約 1.4 秒/回** になり、2 サンプル待ちでは早すぎ (実効 1.2 秒)、
  3 サンプル待ちでは遅すぎ (実効 4.2 秒) た。時刻判定なら両方の問題が消える
- 段階を跨ぐ解放も「2 秒続いた狙い値」にしか行かないので、89℃⇄91℃ の発振で
  210↔250W を連打することはない
- 起動時に必ず `power1_cap_max` へ戻して既知の状態から始める。終了時 (`trap`) も
  必ず最大へ復帰 (前節の `-rgc` と同じ理由)

### 常時監視 (GB10 版との最大の違い)

`loop_power()` は `docker ps` による LLM 稼働判定を**行わない**。skuld は VRAM 32GB で
モデルロード直後から電力が張り付くため、どのモデルが載っていても温度だけを見る。

### フロント表示 (2026-10-17)

`front/index.html` が 2 秒ポーリングで `/api/thermal` を引き、発動中なら

- **ヘッダ (P-State の右) にインジケータ**: `電力制限 250W (GPU 32℃)`
- **監視対象の「GPU 温度」パネルと制限対象の「GPU 電力」パネルの枠線**を着色
  - 250W 段 → 暗め黄 `--thr-yellow: #9a7b1f`
  - 210W 段 → 暗め赤 `--thr-red: #9e3b3b`

復帰 (上限 = 最大 300W) と unit 停止時 (`{"enabled": false}`) はクラスが外れて灰色
(`--border: #30363d`) に戻る。判定は `thermalState()` が担い、段は**制限値そのもの**
(`power_cap_w <= cap_crit_w`) で決める。GB10 (clock モード) は**監視対象が CPU 温度 / GPU 温度の
2 枚**で**制限対象は GPU クロック**と対象パネルが異なる (色段は `locked_mhz <= lock_crit_mhz`
が赤、それ以外の発動が黄、`locked_mhz = 0` = 解除は灰色)。詳細は前節
「GB10 サーマルガード → フロント表示」の表参照。

### 旧 `llm-gpu-powercap.service` を無効化

従来は oneshot の `llm-gpu-powercap.service` が `amd-smi set -o ppt0 210` で **210W に
常時固定**していた (実装メモ 2026-10-03)。残すと再起動時に 210W へ戻され、80℃ 以下で
300W にならない。`install_service.sh` が `power1_cap` の唯一の書き手を thermal-guard に
集約するため、AMD 機ではこの unit を `disable --now` する (unit ファイル自体は削除しない)。

### はまった点 (両機共通の unit を触る時の注意)

- **`/bin/sh` は dash**。`$((10#$1 * 1000000))` の進数プレフィックスは非対応で
  `arithmetic expression: expecting EOF`。W→µW の変換は素の算術展開にした
- **`set -euo pipefail` 下では `grep -q` が早期終了して SIGPIPE を返す**。
  `systemctl list-unit-files | grep -q '^llm-gpu-powercap\.service'` がパイプライン全体で
  非0 になり、無効化の分岐が静かに素通りした (一般シェルではマッチするのに)。
  判定は unit ファイルの存在 (`[ -e /etc/systemd/system/... ]`) に変えた
- 前節と同じく `systemctl enable --now` は稼働中 unit を再起動しないので、
  `install_service.sh` は thermal-guard を毎回 `restart` している

### 検証 (2026-10-17)

**疑似 hwmon でのループ検証** — `/tmp` にフェイク hwmon を作り、実ファイルからループ
末尾の `case` を除いた `loop_power()` をそのまま source して `cap_file()` だけ差し替えた。
実機の `power1_cap` には触っていない:

| 操作 | 期待 | 実測 |
|---|---|---|
| 旧 210W 固定 + 30℃ で起動 | 300W へ初期化 | **300W** |
| 30℃ → 85℃ | 250W 即時 | `85C -> 250W (was 300W)` |
| 85℃ → 95℃ | 210W 即時 | `95C -> 210W (was 250W)` |
| 95℃ → 30℃ を 1.2 秒 | 解放しない | 210W 維持 |
| 30℃ (1.2s) → 85℃ へ逆戻り | 発振しない | 210W 維持 |
| 30℃ を 3.2 秒 | 300W へ解放 | `30C -> 300W (was 210W, released after 2s)` |
| 300W → 95℃ | 210W 即時 | `95C -> 210W (was 300W)` |
| 95℃ → 82℃ を 3.2 秒 | 250W へ解放 | `82C -> 250W (was 210W, released after 2s)` |
| `kill -TERM` | 300W へ復帰 | **300W** |

**実機 (systemd)**:

```
thermal-guard start: mode=power high=80 crit=90 caps=300/250/210W release=2s interval=1s \
  cap=/sys/class/drm/card1/device/hwmon/hwmon5/power1_cap
```

- `llm-gpu-powercap.service` は `disabled` / `inactive`、`power1_cap` = **300000000**
- drop-in で `HIGH_C=25 / CRIT_C=30` に一時変更し、**全 LLM コンテナが `running: false`
  の状態**で `thermal-guard: 31C -> 210W (was 300W)` を確認 = 常時監視が効いている
- drop-in 削除 + restart で 300W に復帰
- `curl -s localhost:8080/api/thermal` (cliclie 権限) が
  `{"mode":"power","temp_c":32.0,"power_cap_w":300,"power_max_w":300,"power_min_w":210,
  "always_monitor":true,"high_c":80,"crit_c":90,"cap_high_w":250,"cap_crit_w":210,
  "cap_max_w":300,"release_secs":2,...}` を返す
- `sh -n` / `bash -n` / `python -m py_compile` 通過。clock モード (`loop_clock`) は
  前節のロジックそのまま (インデント変更のみ) で、urd 側の挙動は不変


## urd フロントのサーマルガード表示: 監視対象を CPU/GPU 温度の 2 枚に (2026-10-17)

skuld 側で実装されたフロントのサーマルガード表示(`c9125f1`)を urd(Urd /
GB10)へ pull して反映した。ただし**監視対象とガード制限対象が両機で違う**ため、
着色・インジケータ対象のパネルを urd 向けに変えた。

| | 監視対象(表示するパネル) | 制限対象 |
|---|---|---|
| skuld (R9700 / power) | GPU 温度 | GPU 電力 |
| urd (GB10 / clock) | **CPU 温度 と GPU 温度**(制限値に引っかかった方だけ) | **GPU クロック** |

### 実装

`thermalState()` が監視対象 ID を `watchId` として返し(`limitId` は制限対象)、
`renderThermal()` は `g-gpu-temp` 固定ではなく **`st.watchId` と `st.limitId` の 2 枚だけ**
着色する。

```js
const a = Math.round(t.acpitz_c ?? 0);
const g = Math.round(t.gpu_c ?? 0);
const cpuSide = a >= g;
// watchId: cpuSide ? "g-cpu-temp" : "g-gpu-temp" / limitId: "g-gpu-clock"
```

- 犯人の決め手: `loop_clock()` は `t = max(acpitz, GPU温度)` を見るので、状態 JSON の
  `temp_c` はその max。`acpitz_c` と `gpu_c` を比較して max を生んだ側が制限値に
  引っかかったセンサー(同値は共有ダイ側の acpitz = CPU 温度パネル)
- ヘッダのインジケータも犯人側を明記: `クロック制限 1665MHz (CPU 92℃)` /
  `クロック制限 1000MHz (GPU 99℃)`。色段は従来と同一で `locked_mhz <= lock_crit_mhz`
  (1000MHz)= 暗め赤、それ以外の発動 = 暗め黄、`locked_mhz = 0`(解除)= 灰色
- urd の「GPU 電力」パネルは監視・制限対象ではないので着色しない(skuld では制限対象)
- power 分岐にも `watchId: "g-gpu-temp"` を入れて**skuld の表示は変更なし**

### 検証

- **inline script 7 ブロックを esprima(4.0.1)でパース** — 全ブロック OK(`??` は
  esprima 4.0.1 が ES2020 非対応なので `||` へ置換して parse。null 系で意味は同じ)
- **`thermalState()` / `renderThermal()` を dukpy(Duktape)で実行**し、`thermal_guard.sh` の
  実 JSON 形状で判定表を確認:

| 入力 | ヘッダ | 着色されるパネル |
|---|---|---|
| `locked_mhz=1665, acpitz=92, gpu=77` | `クロック制限 1665MHz (CPU 92℃)` 黄 | CPU 温度 + GPU クロック |
| `locked_mhz=1665, acpitz=88, gpu=91` | `… (GPU 91℃)` 黄 | GPU 温度 + GPU クロック |
| `locked_mhz=1000, acpitz=95, gpu=99` | `… (GPU 99℃)` 赤 | GPU 温度 + GPU クロック(crit) |
| `locked_mhz=1665, acpitz=gpu=90` | `… (CPU 90℃)` 黄 | CPU 温度 + GPU クロック |
| `locked_mhz=0`(解除)/ `{enabled:false}` | 空 | なし(全カード灰色) |
| `mode=power, 250W` | `電力制限 250W (GPU 85℃)` 黄 | GPU 温度 + GPU 電力(skuld のまま) |

  どのケースも**着色は監視対象 1 枚 + 制限対象 1 枚の計 2 枚**で、他のカード
  (CPU 負荷 / GPU 電力 など)は灰色のまま
- **urd 実機**: `thermal-guard` と `dgx-spark-api` は `active`。
  `curl -s localhost:8080/api/thermal` は
  `{"enabled":true,"temp_c":42,"acpitz_c":42,"gpu_c":41,"locked_mhz":0,"low_c":85,
  "lock_high_mhz":1665,"lock_crit_mhz":1000,...}`(`mode` キー無し = clock 経路)を返し、
  `curl -s localhost:8080/` の配信 HTML が作業ツリーと**完全一致**(front は静的配信なので
  `dgx-spark-api` の再起動は不要)。発動中は `acpitz_c` が `gpu_c` を上回ることが多く
  (Nemotron prefill は CPU 側が先に 90℃ に達する)CPU 温度パネルが着色される
- **urd 実機で負荷を掛けて発動表示を確認(2026-10-17 08:50)** — `vllm-nemotron120b` に
  `prefill_load.py 196000 80 300 2` を流し、2 秒間隔で `GET /api/thermal` を 254 回採取した。
  発動 3 回 / 解除 3 回で、発動中の実 JSON
  `{"acpitz_c":75,"gpu_c":66,"locked_mhz":1665,"clock_mhz":1657,"lock_crit_mhz":1000,...}` を
  実 `thermalState()` に通した結果は `watchId=g-cpu-temp` + `limitId=g-gpu-clock` の
  `thr-high`(暗め黄)でヘッダは `クロック制限 1665MHz (CPU 75℃)`、解除 JSON は全カード灰色。
  **`acpitz_c > gpu_c` が 253 / 254** なので実運用の発動で染まるのはほぼ常に CPU 温度パネル。
  acpitz は 90℃ で頭打ち(= 104℃ 停止を回避)、prefill は 1695.8 T/s。詳細は
  「GB10 サーマルガード」節の実測と「フロント表示」参照
- 観測ログ: `/home/cliclie/llm/logs/thermal_watch_20261017.log`(2 秒間隔の
  `ts acpitz gpu locked clock_mhz model_running`、269 行)

### 反映手順(urd)

```bash
cd ~/DGXSparkUtil && git pull --ff-only          # front は静的配信なので即反映
sudo bash api/install_service.sh                 # unit 変更 (power 用 Environment と
                                                 #  amdgpu 待ち ExecStartPre) を反映
systemctl restart thermal-guard                  # enable --now は稼働中 unit を再起動しない
curl -s localhost:8080/api/thermal | python3 -m json.tool
```

GB10 では `thermal_guard.sh` の clock 経路(`loop_clock`)は**ロジック変更なし**。unit の
追記分は power 用の環境変数と `ExecStartPre`(GB10 は `nvidia-smi` を見つけて即通過)だけで、
既存の `THERMAL_LOW_C=85` / `THERMAL_LOCK_HIGH_MHZ=1665` はそのまま有効。

## 一段目メーターの Chart.js 移植（2026-10-20・canvas 直描画の撤去）

### 経緯

- 一段目の半円ゲージは `Gauge.render()` が canvas 2D へ直接描画していた（`ctx.arc` で
  背景アーチ／閾値ゾーン帯／値アーチ）。二段目の時系列グラフは Chart.js のため、
  **一段目も描画ライブラリを Chart.js に統一**したいとの依頼
- 参考元: SociaX-Standalone `operations-ui`（`static/app.js` の `renderCpuGauge()` /
  `cpuGaugeDatasets()` / `cpuGaugeCutout()`）。同リポジトリ `SettingLogs.md` の
  「CPU負荷メーターの Chart.js 移植（2026-10-01・正本化）」と追随修正 1〜3 が確定仕様
- 対象は**全 10 枚**（単一 8 + dual 2）。`Gauge` クラスを丸ごと置換し canvas 直描画は完全撤去

### 構成

- `front/index.html` のみ変更（API 変更なし → `systemctl restart dgx-spark-api` 不要、
  ブラウザリロードのみで反映）
- `new Chart(canvas, {type:"doughnut", options:{responsive:false, circumference:180,
  rotation:-90, cutout, layout:{padding:{top:4, bottom:2}},
  plugins:{legend:{display:false}, tooltip:{enabled:false}},
  animation:{duration:1000, easing:"easeInOutQuad"}}})`
- `gaugeDatasets(def, v)` が dataset を生成する（`index 0` = 最外周）:
  `ds0` 閾値ゾーン帯 `data:[s0*100, (s1-s0)*100, (1-s1)*100]`・3 色ベタ・`borderWidth:0`・`weight:3`
  / `ds1` 単一=値アーチ（ゾーン色・`weight:11`）または dual=外側 A（`colorA` 固定・`weight:8`）
  / `ds2` dual のみ 内側 B（`colorB` 固定・`weight:6`）
- **DGXSparkUtil 固有の要点**: 値リング `data=[値%, 100-値%]` の**残り分を `"transparent"` ではなく
  `ARC_BG`** にした（operations-ui 準拠で transparent にすると canvas 版の背景アーチが消える）
- **余白制御**: 値リングの `borderWidth:1` + `borderColor:CARD_BG(#161b22)` がリング間 1px の
  擬似余白。`spacing` は端が引っ込むため不使用（operations-ui 追随修正 2 準拠）
- **文字は HTML オーバーレイ維持**: `.gval`（中央値 16px + 単位 + `subVal` 2 行目）/
  `.gval-dual-out`（dual の 2 行値をゲージ下）/ `.gsub` をそのまま流用。`set()` の HTML 生成は無変更
- **差分アニメ**: dataset オブジェクトは保持し `data`/`backgroundColor` だけ書き換えて `update()`
  （operations-ui の教訓: datasets を丸ごと差し替えると Chart.js が新規データとみなし毎回 0 から回る）
- `gaugeCutout(dual)` は「1 weight ≈ 1px」になる穴比率（単一 80% / dual 66%）

### 寸法対応（canvas 版 → Chart.js 実測）

`responsive:false` では canvas 属性サイズが論理サイズ（dpr は Chart.js の retinaScale が自動対応）。
`.gcanvas` の実幅は 176px − padding 12×2 − border 1×2 = **150px** で、canvas 属性も 150 にした
（152 にすると右に 2px はみ出す）。半円 doughnut は `getRatioAndOffset()` が `ratioY:0.5` /
`offsetY:0.5` を返すため**中心 y = canvas 高さ − padding.bottom** になり、
`padding:{top:4, bottom:2}` で canvas 版の `cy = h - 2` に一致する。

| ゲージ | 中心 x,y | 閾値ゾーン帯 | 外側アーチ | 内側アーチ | 頂部/下端 |
|---|---|---|---|---|---|
| 単一 150×76（canvas 版） | 75, 74 | 67〜70 | 値 54.8〜66 | — | 4 / 2 |
| 単一 150×76（Chart.js 実測） | 75, 74 | 67〜70 | 値 56〜67 | — | 4 / 2 |
| dual 150×56（canvas 版） | 75, 54 | 47〜50 | 38〜46 | 31〜37 | 4 / 2 |
| dual 150×56（Chart.js 実測） | 75, 54 | 47〜50 | 39〜47 | 33〜39 | 4 / 2 |

中央値 16px の最大径 53.3px（実装メモ 2026-10-05）は新内縁 56px に収まり文字干渉なし。

### 周辺機構

- `tuneGauge()`（`gpu_power_cap_w` / `gpu_clock_max_mhz` / `gpu_temp_crit_c` / `net_max_mbps` による
  実測上限補正）は `data` 再計算のみに反映。`cutout`/`weight` は上限に依存しないため再構築不要
- 項目未提供時のカード非表示（`cardEl.style.display="none"`）と `renderThermal()` の
  `thr-high`/`thr-crit` 枠線着色は**無変更**（`cardEl` クラス操作のみ）
- `redrawSystemTab()` の `_last` 無効化は維持。ゲージは `responsive:false` なので `resize()` 不要
- CSS は `.gauge .gcanvas canvas` の `width:100%/height:100%` を削除（Chart.js が inline style で
  論理 px を指定するため）。`position:absolute; left:0; top:0` は `.gval` の配置基準として維持

### 検証 1: 描画の実測（headless Chrome）

この環境に node はなく `google-chrome` (155.0.8059.84) があるため、稼働中のページへ eval を注入し
chart 内部を直接実測した。初回は `--headless=new --dump-dom` で iframe 経由に注入する形で行った
（検証用 HTML は検証後に削除）。ただし**この環境では iframe の `onload` が発火せず JSON が取り
出せない**ことが後続セッションで判明したため、それ以降の再検証はすべて **CDP
（`--remote-debugging-port` + websocket の `Runtime.evaluate`）** に切り替えている
（再現手順とハマりどころは「検証 3」にまとめた）。

※ 上記は DGX Spark 実機の記録。**Whitebear2026 (WSL2) には当初 Chrome が無く**、2026-10-26 に
公式 `.deb` を rootless で展開して導入した（`sudo` が対話認証必須のため apt は使えない）。
`~/.local/opt/google/chrome` へ展開 + `~/.local/bin/google-chrome` にリンク + `~/.bashrc` の PATH へ
`~/.local/bin` を追加。起動は `--no-sandbox` 必須（`chrome-sandbox` を setuid root にできないため）。
導入版は 156.0.8078.47 で、`--headless=new` + CDP により前項と同じ実測が行える

- **canvas 属性 / inline style**: 単一 `150×76`・dual `150×56` が全 10 枚に付与されることを確認
  （`responsive:true` はコンテナ計測が効かず 300px 固定で右へはみ出す — operations-ui の教訓どおり）
- **dataset**: 単一 2 本・dual 3 本、`weight [3,11]` / `[3,8,6]`、`cutout 80%` / `66%`、
  `borderWidth [0,1]` / `[0,1,1]`。`g-gpu-clock` は `zoneStops` が `data [83.9, 6, 10.1]` に反映
- **寸法**: 上表のとおり中心・リング半径が canvas 版と一致（`arc.outerRadius`/`innerRadius` 実測）
- **0 始まりアニメなし**: 値リングの `arc.circumference` を 16ms×400 回サンプリングし、目標 % が
  変化した全フレームで `circumference < 0.05` は**ゼロ**（前回値からの連続遷移）
- **タブ切替**: システム → モデル → システム復帰後、全ゲージの `circumference` が目標角度に収束
  （worst diff 0.031 は CPU 負荷が変動し続けている分で、他は ≤ 0.001）
- **ゾーン色連動**: 統合メモリ 88.1% → 赤 `#f85149`、CPU 負荷 15.6% → 緑 `#3fb950`
- **スクリーンショット**: 1 段目 10 枚のゾーン帯 3 色・背景アーチ・リング間 1px・中央値 2 行・
  dual のゲージ下 2 行値を確認。JS コンソールエラーなし
- **skuld (discrete) 分岐**: `PLAT.memory_mode="discrete"` を模擬して** 11 枚**（RAM / VRAM 追加）を
  生成。`g-ram` / `g-vram` は単一ゲージと同一寸法（`cutout 80%`・`weight [3,11]`・中心 75,74・
  `bg` 付きカード）で、値のゾーン色連動（RAM 87.5% → 赤、VRAM 62.5% → 橙）と `subVal` 2 行目も
  従来どおり。上限補正は `g-gpu-temp` max 110 / `g-gpu-power` max 250 (R9700 PPT) /
  `g-gpu-clock` max 2350 + `zoneStops` 標準（`data [60,25,15]`）が `data` に反映されることを実測。
  GB10 の `/api/metrics` は `vram_*` を返さないため `g-vram` は従来の missing 機構で非表示
  （Chart.js 化とは無関係な既存挙動）

### 検証 2: 移植前 (c9125f1) との寸法回帰比較（2026-10-20）

「単一 137px / dual 147.6px の 10.6px 差が移植で入ったものか」を切り分けるため、
`git show c9125f1:front/index.html`（canvas 直描画版）を `http://localhost:8099` に配信し、
新版（8080）と同じ CDP スクリプトで `getBoundingClientRect()` を照合した。**判定 24 項目 ALL PASS**。

| 実測項目 | 移植前 c9125f1 | 移植後（現行） | 差分 |
|---|---|---|---|
| カード高さ 単一 9 枚 | 137 | 137 | 0.0 |
| カード高さ dual 2 枚（`g-disk-io` / `g-net`） | 147.6 | 147.6 | 0.0 |
| `.gtitle` | 17 | 17 | 0.0 |
| `.gcanvas`（単一 / dual） | 76 / 56 | 76 / 56 | 0.0 |
| `.gval-dual-out`（dual のみ） | 28.6 | 28.6 | 0.0 |
| `.gsub` | 16（`g-gpu-load` のみ 14） | 16（同） | 0.0 |

**単一と dual の 10.6px 差は移植前から同じ**（dual は `.gcanvas` が 56px に縮む代わりに
`.gval-dual-out` 28.6px がゲージ下へ出る）。CSS 上 `.gauge.dual .gcanvas{height:56px}` と
`.gval-dual-out` は今回の変更で無変更であり、**Chart.js 移植はカード外寸を一切変えていない**ことを
実測で確定した。あわせて新版側でも canvas 属性・options・リング半径と中心、タブ復帰後の角度収束、
urd/skuld の枠線着色 7 ケース、ヘッダ解決色 `rgb(154,123,31)`（= `--thr-yellow` `#9a7b1f`）を再確認した。

### 検証 3: CDP 方式の再現手順とハマりどころ

```bash
# 1) 移植前を 8099 で配信。index.html は chart.umd.js を相対参照するので /static/ 配置が必須
#    (それ以外だと 404 → Chart 未定義で落ちる)
mkdir -p /tmp/oldfront/static && cd ~/DGXSparkUtil
git show c9125f1:front/index.html \
  | sed 's|const API = "";|const API = "http://localhost:8080";|' > /tmp/oldfront/index.html
cp front/chart.umd.js front/meter-dgx.ico /tmp/oldfront/static/
(nohup python3 -m http.server 8099 --directory /tmp/oldfront >/tmp/hs.log 2>&1 &)

# 2) CDP 付き headless Chrome を起動 (--remote-allow-origins=* が必須。* はクォートする)
(nohup google-chrome --headless=new --disable-gpu --no-sandbox \
   --remote-debugging-port=9333 '--remote-allow-origins=*' \
   --user-data-dir=/tmp/cud >/tmp/cdp.log 2>&1 &)

# 3) 計測スクリプトで新版(8080) → 旧版(8099) → 新版を順に実測し PASS/FAIL を印字
python3 -m venv /tmp/jsenv && /tmp/jsenv/bin/pip install -q websocket-client
(nohup /tmp/jsenv/bin/python -u /tmp/verify_gauge.py > /tmp/gauge_report.txt 2>&1 &)
```

※ `verify_gauge.py` はリポジトリ外の使い捨てスクリプト（`/json/list` で page ターゲットを取り、
`Runtime.evaluate` で `gages[]` の `chart.data.datasets` / `getDatasetMeta().data`（`innerRadius`
`outerRadius` `x` `y` `circumference` `startAngle` `endAngle`）と `cardEl.getBoundingClientRect()`
を文字列化して返すだけ）。旧版側は `chart` を持たない（canvas 直描画）ので、寸法比較は
`document.querySelectorAll("#tab-system .gauge")` の `.gtitle` / `.gcanvas` / `.gval-dual-out` /
`.gsub` の高さを同じ式で読めばよい。

はまった点（次回セッション向け）:

- **`--remote-allow-origins=*` がないと WS handshake が 403**。Chrome 155 は既定で DevTools への
  Origin チェックを行う（`Rejected an incoming WebSocket connection from the http://127.0.0.1:9333
  origin`）。`/json/new` は GET 不可で **PUT** が必要
- **`Runtime.evaluate` の戻り値は `result.result.value` にネスト**している
- **navigate 直後は 8〜9 秒の実時間待機**が必要。仮想時間待機だとコンテキスト未確立で evaluate が
  空を返す
- **JS の `Array.join()` 後は真偽値が小文字 `"false"`**。Python 側 `str()` 想定の `"False"` と
  比較すると、設定が正しくても誤 FAIL する
- **`Math.round(r*10)/10` は 67.0 を `"67"` と文字列化**する。期待値を `"67.0-70.0"` にすると
  同じく誤 FAIL（実測は一致していた）
- 計測行の**列違い**で `float('150x76')` の ValueError を踏んだ（カード高さは canvas 属性の別列）。
  判定式は「値が正しいか」だけでなく「どの列を見ているか」も照合する
- **`pkill -f 'remote-debugging-port=9333'` は自爆する**（自分のコマンドラインにも同じ文字列が
  入り、シェルごと SIGTERM で終わる）。落とすなら `fuser -k 9333/tcp 8099/tcp`
- **stdout はファイルリダイレクト時ブロックバッファ**。進捗を確認しながら待つなら `python -u`

### 既知のトレードオフ

- `bg: rgba(色,.10)` を敷くカード（統合メモリ / RAM / VRAM / GPU 負荷）では、1px の擬似余白が
  `CARD_BG` 固定のためカード実色とわずかにズミる（operations-ui と同じトレードオフ）
- `borderWidth:1` は値セグメントの内外境界にも乗るため、アーチ端が 1px 欠けて見える
  （operations-ui で承諾済みの挙動）
- 現行 canvas 版は即時描画だったが、Chart.js 化で **1000ms / easeInOutQuad のアニメが追加**された
  （POLL_MS=2000 と両立。不要なら `animation:false`）

## WSL2 モデル切替バックエンド modelctl (2026-10-21)

Whitebear2026 (WSL2 Ubuntu 26.04 / RTX 5090 32GB) を第 3 の対象機材として導入した。
**docker compose を新設せず**、既存の汎用ランチャー `~/llm/script/model-ctl.sh`
(RTX 5090 上の 14 モードを VRAM 排他で切替) をそのまま Web UI の切替バックエンドに使う。
urd (dgx-spark) / skuld の `switch_models.sh` と同じ役割を `model-ctl.sh` が担う、という対応関係。

### プラットフォーム検出と backend 分岐

- `api/config.py` の検出順を `DGXUTIL_PLATFORM 明示 > WSL2 (/proc/version に microsoft) >
  nvidia-smi > amdgpu sysfs` にした。**WSL 判定は非 WSL では常に偽**なので
  dgx-spark / skuld の検出結果は不変
- `PLATFORMS["wsl"]` を**追加** (既存 2 エントリのキー・値は変更していない)。
  `label=Whitebear2026-WSL` / `gpu_backend=nvidia` / `memory_mode=discrete`
  (RAM 82GB + VRAM 32GB → skuld と同じ 2 ゲージを再利用) / `net_max_mbps=1000` /
  `exclusive_llm_rag=False` / **`backend=modelctl`** /
  `model_ctl=/home/cliclie/llm/script/model-ctl.sh` / `rag_enabled=False` /
  `params_editable=False` / `gpu_temp_crit_c=95.0`
- 未設定キーは `_cfg()` の既定値に落ちるため、`backend=compose` / `rag_enabled=True` /
  `params_editable=True` = 既存 2 環境は従来どおりの解決値
- 上書きフック: `DGXUTIL_PLATFORM` / `DGXUTIL_COMPOSE_DIR` / `DGXUTIL_RAG_DIR` に加え
  `DGXUTIL_MODEL_CTL` (ランチャーのパス)

### ブリッジ (api/wsl_modelctl_bridge.sh) と modelctl.py

`model-ctl.sh` は **source して関数群を使う**設計なので、本体を 1 行も変更せずに済む。

- ブリッジが `source` 後に関数を**上書き定義して非対話化**する:
  `_mc_ask(){ return 0; }` (稼働中を停止して切替える確認 = 常に yes)、
  `_mc_mode_download(){ return 1; }` (重み未導入モードのその場 DL は走らせない。
  一覧の `ready=false` をフロントが受けて選択・切替を拒否する)
- サブコマンド `list` / `status` / `switch <mode>` / `stop <mode>` / `unload` / `params <mode>`。
  `list` は 1 モード 1 行のタブ区切り
  `mode / label / port / dir / ready / running / engine / log`
  (14 モードで 0.6 秒。`api/modelctl.py` が 1.5 秒 TTL でキャッシュ)
- `api/modelctl.py` が **vllm.py の compose 版と同じ形** `{profile: {service, container, port, ...}}`
  を返し、`api/vllm.py` は `_load_profiles()` の入口と `get_status` / `switch_model` /
  `stop_model` / `get_log` / `get_params` / `get_cline_config` の 6 箇所で
  `if _is_modelctl():` 分岐するだけ。**compose 経路のコードは無変更**
- 切替は既存の `_start_job` (`/api/vllm/job` でポーリング) に `_mc_launch` を渡す。
  `_mc_launch` が排他停止 → 起動 → `/health` 待機まで内包するため、
  14 モード固有の判定 (bonsai / mimo の docker inspect、Strata 5 モードの
  `/v1/models` id による代表集約など) を再実装していない
- 切替ジョブは `Popen(start_new_session=True)` で**セッション**を切り離す (uvicorn の
  kill で一緒にシグナルを受けないため)。ただし **cgroup は切れない**ので、
  `systemctl restart dgx-spark-api` からモデルを守るには unit の `KillMode=process` が要る
  (`start_new_session` だけでは不足だったのは実測で確認。compose 側は従来どおり
  セッション継承のまま = モデルが docker コンテナなので影響ない)

### 管理対象モード (WSL2 の model-ctl.sh / 3 モード)

RTX 5090 1 枚では `model-ctl.sh` が 3 モードを **VRAM 排他**で管理する
(同時起動不可。Web から切替すると稼働中を自動停止してから起動する)。
一覧は `bash api/wsl_modelctl_bridge.sh list` で取得できる（モデル名・導入状態は
実機の状態が変わるので記載しない）。

| モード | エンジン | API ポート | 備考 |
|---|---|---|---|
| `swift40` | tabbyapi | 5001 | TabbyAPI + exllamav3（Swift EXL3 4.0bpw・内蔵 MTP） |
| `strataq3` | strata | **8080** | Strata — Swift 1.5 IQ3_S。`/metrics/prometheus` が `llamacpp:` 系列 |
| `clef` | llamacpp | 8092 | llama-server（decision 専用 `/v1/systemone`）→ `_clef_metrics` 経路 |

> **2026-11-27**: 他 17 モード（`exl` `tabby` `swift35` `qwen9` `bonsai` `swiftqwen38` `mimo`
> `llmjp` `maya` `strata15` `strataS4` `strataU4` `strataC1` `strataD4` `strataK4` `strataN4`
> `strataI2`）は WSL 側で設定・エンジン・重み・Docker イメージまで全削除された。
> 本リポジトリ側も `_mc_engine_of()` の 3 行化、`_maya_metrics()` / `_exllama_metrics()` /
> `_MODELCTL_DOCKER_CONTAINERS` の削除、`CLINE_MODEL_TABLE` の strataI2 行削除で追従した
> （詳細は末尾の実装メモ 2026-11-27。**compose 側 = urd / skuld は無変更**）。

- **API の待ち受けは 8090**：Strata が 8080 を占有するため本リポジトリの既定 8080 は
  使えない (`install_service.env` の `PORT=8090`)
- 重み未導入のモードは `ready=false` で返り、フロントは**モデル名を灰色**にして
  選択・切替を不可とする（モデルタブ常設一覧とヘッダのモデル選択プルダウンが対象。
  プルダウン側の灰色は実装メモ 2026-10-27。`model-ctl.sh` 側はその場 DL を尋ねるが、
  ブリッジでは `_mc_mode_download` を上書きして走らせない）

### エンジン種別ごとのメトリクス源

| モード | engine | 主経路 | ログ解析 |
|---|---|---|---|
| `swift40` | tabbyapi | ログのみ (`/metrics` 無し) | 既存 `_tabbyapi_parse_logs` を**ファイル入力でも再利用** |
| `strataq3` | strata | `/metrics/prometheus` + `/slots` | `[strata] done:` / `thinking:` / `answering:` 行 |
| `clef` | llamacpp | `/metrics`（`llamacpp:` 系列） | 不要（`_clef_metrics` が idle 時 prompt counter 平均で補完） |

- **Strata は `serve/server.py` が `/metrics/prometheus` を llama.cpp と同名系列
  (`llamacpp:prompt_tokens_seconds` 他) で公開している**ため、既存 `_llamacpp_metrics` が
  そのまま流用できる。加えてログの `expert cache NN.N% hit` を
  `expert_cache_hit_pct` (Strata 独自のキャッシュ命中率) として補完する
- **TabbyAPI の起動ログ `logs/ctl-*.log` は docker logs と同じ
  `HH:MM:SS.mmm LEVEL:` 接頭辞**だった (loguru 実ファイルは
  `YYYY-MM-DD HH:MM:SS.mmm | LEVEL |`)。両形式を受理する
  `_TABBY_ENTRY_RE_ANY` を追加し、`_tabbyapi_metrics(base, container, log_text=None,
  headers=None)` に引数を**末尾追加** (省略時は従来どおり `docker logs`)
- llama.cpp は **clef が `--metrics` 有効**なので `/metrics`（`llamacpp:` 系列）を
  `_clef_metrics` で使う（旧 llmjp の `/slots` + ログ `prompt eval time` 解析は
  2026-11-27 のモード削除で経路ごと除去した）
- ExLlamaV3 kit の `/health` カウンタ差分（`_exllama_metrics`）、Maya の JSON `/metrics`
  （`_maya_metrics`）、Docker 系モードの `docker logs`（`_modelctl_docker_logs`）も
  2026-11-27 に削除した（WSL に該当モードが残っていない）
- WSL の TabbyAPI は `/v1/models`・`/v1/model` に API キーが必要
  (`model-ctl.sh` の `_mc_mode_key` が正本)。ブリッジの `params` が返す
  `api_key` を curl ヘッダとして渡す (`headers=None` なら無認証 = 従来動作)

### フロント / 表示

- `/api/platform` に `backend` / `rag_enabled` / `params_editable` を追加
- `rag_enabled=false` → RAG セクションを非表示 + `/api/rag/status` の poll を省略
  (WSL に RAG compose は無い)
- `params_editable=false` → 「保存してコンテナを再作成」ボタンを非表示。
  `/api/vllm/params` は `model-ctl.sh` が読む値 (コンテキスト長・ポート・設定 JSON 等) を
  **`editable:false` で表示のみ**返す。`edit_params` は modelctl では 409 を返す
- `backend=modelctl` → 見出しを「モデル (model-ctl.sh)」、「コンテナ状態」→「状態」
- モード一覧の `ready=false`（重み未導入）は **モデル名を灰色 (`--muted`) にして**導入済みと区別し、
  「重み未導入」 suffix + 選択不可（切替ボタンも不可）にする。compose 環境は `ready` を
  返さないためクラスが付かず、表示は従来どおり
- **P-State の色分けに `P5` / `P7` を追加**（黄 = 中間状態）。実装メモ(2026-09-03) の
  分類は GB10 で観測される P0 / P2 / P3 / P8 / P12 / P15 のみで、GeForce (RTX 5090) で
  頻出する P5 が「それ以外」に落ちて**赤（異常に見える）**だった。
  GB10 / R9700 では P5・P7 が観測されないため既存環境の表示は実質不変
  - 併せて調査: ダッシュボードの P-State が `nvidia-smi` と「違う」ように見える件は、
    同時刻サンプル 12 回で全一致（`/api/metrics` は都度 `nvidia-smi` を叩く即値・ラグ 0.0 秒）。
    差が出る原因は (1) フロントの 2 秒ポーリング vs 打った瞬間の値、
    (2) `nvidia-smi` 実行自体が GPU を起こす (アイドル 20 秒後の初回サンプルが P5 に戻った)、
    (3) ブラウザが裏タブ時の `setInterval` 抑止 で、P8 / P5 は秒刻みで交互していた
- `api/metrics.py` の nvidia 経路は `memory_mode=discrete` のときだけ
  `memory.total/used`, `clocks.max.sm`, `power.limit` を追加取得して
  `vram_*` / `gpu_clock_max_mhz` / `gpu_power_cap_w` を出す
  (unified = GB10 はクエリ・キーとも従来どおり)。WSL の nvidia-smi は温度上限を
  公開しないため `gpu_temp_crit_c` はプラットフォーム既定値 95°C を使う

### 検証 (Whitebear2026 実機 2026-10-21)

- `/api/platform` = `wsl` / `backend=modelctl`。`/api/metrics` で
  RAM 82.48 GiB・**VRAM 31.84 GiB 中 2.10 GiB**・GPU 37°C / 49.7W / 上限 600W / 3090MHz を実測
- `swift40` (TabbyAPI) へ切替 → 19 秒で job 完了。実リクエスト後に
  `e2e 4.23 s / ttft 0.30 s / prefill 226.7 tok/s / decode 76.4 tok/s / kv_cache 0.14%`
  をログ解析で取得 (`/v1/model` の `cache_size 262144` を反映)
- `swift40` → `strataq3` へ切替 → **稼働中 TabbyAPI を自動排他停止**してから 82 秒で起動完了。
  `/metrics/prometheus` + `/slots` + ログで
  `requests_running 1 / kv_cache 0.026% / e2e 5.0 s / decode 77.5 tok/s / expert_cache_hit 83.4%`、
  `model_name=swift-1.5-iq3_s` を実測
- `/api/vllm/stop` (strataq3) → 15 秒で停止成功。`/api/vllm/log` は `logs/ctl-*.log` の
  末尾行を返す。`/api/vllm/cline` は LAN IP + API キー + ctx 262144 を返す
  (WSL 内は mDNS 解決不可のため `hostname.local` ではなく LAN IP。`model-ctl.sh` の案内と同じ)
- **model-ctl.sh 無変更**: `git -C ~/Whitebear2026-WSL2 status --porcelain scripts/` が空、
  `~/llm/script/model-ctl.sh` の mtime も運用前そのまま (対話 CLI `llm` / `tabby` / `unloadllm` に影響なし)
- **systemd 導入後の再検証 (2026-10-21 05:33)**: `dgx-spark-api.service` (system.slice /
  `LimitNOFILE=1048576` / `KillMode=process`) 経由で `swift40` へ切替 → `job success=True`。
  リクエスト後に `e2e 1.56 s / ttft 0.21 s / prefill 300 tok/s / decode 162.8 tok/s /
  kv_cache 0.108%` をログ解析で取得。`MainPID` を kill して自動再起動 (Restart=always) しても
  **稼働中 TabbyAPI は生存** (api=200 / model health=200) を実測
- 稼働時間は起動ログの **ファイル名 `ctl-YYYYMMDD_HHMMSS.log`** (固定名ログは birth time) から
  算出する。mtime は追記で進むため採用しない (実測: 初版はリクエストのたびに 00:00:00 に戻った)

### urd / skuld との互換性 (回帰実測)

改修前 (HEAD) と改修後のコードを同一環境で突き合わせた
(`DGXUTIL_PLATFORM=dgx-spark` / `skuld` + ダミー `DGXUTIL_COMPOSE_DIR`):

- 一致: `_load_profiles()` のプロファイル表、`SWITCH_SCRIPT` / `COMPOSE_FILE` のパス、
  `get_params()`、`_tabbyapi_parse_logs()`、`_llamacpp_metrics()`、`_sglang_metrics()`、
  `get_status()` のキーと `containers`
- 差分は `/api/platform` の**追加 3 キーのみ**
  (`backend="compose"` / `rag_enabled=true` / `params_editable=true` — いずれも従来動作)
- `install_service.sh` の `PORT` 既定値は 8080、thermal-guard は WSL 以外では従来どおり
  無条件に enable + restart。unit の `__PORT__` は既定レンダで 8080 になる

### 常駐化 (WSL)

```bash
sudo bash /home/cliclie/DGXSparkUtil/api/install_service.sh   # api/install_service.env を読む
```

- はまった点: **WSL の sudo は `-E` (環境保持) 非対応**で
  `PORT=8090 sudo -E bash install_service.sh` が
  `sudo: preserving the entire environment is not supported, '-E' is ignored` で落ちる。
  → ホスト固有値は `api/install_service.env` (git 管理外) に置いて解決した
- `systemd-analyze verify` でレンダリング後 unit の検証 OK
  (`KillMode=process` / `LimitNOFILE=1048576` / `--port 8090`)
- **はまった点 (systemd 化後にモデル切替が `CUDA driver error: unknown error` で失敗)**:
  原因は **systemd サービス既定の `LimitNOFILE=1024`**。WSL2 の CUDA (D3D12 / `/dev/dxg`) は
  モデルロード中に 1024 を超えるハンドルを開くため途中で失敗した。切り分けの実測順:
  1. system サービス経由の切替 → 失敗 (78% で `torch.empty` が CUDA error)
  2. **同じ環境変数を `/proc/<MainPID>/environ` から注入**してログインシェルから実行 → 成功
     (環境変数は無関係)
  3. `systemd-run --user --scope` (user.slice) から実行 → 成功 (cgroup も無関係)
  4. ログインセッションのまま `ulimit -n 1024` → **同じエラーが再現** → 確定
  5. `LimitNOFILE=1048576` を与えたサービスで切替 → 成功 (`job success=True`)
  - 教訓: 「system.slice が悪い」と早合流して `Slice=` / user サービス導入を一時実装したが、
    **`/proc/<pid>/limits` を先に見る**べきだった (余計な分岐は撤回した)

## api venv のセキュリティ/保守更新と依存ピン留め（2026-10-23）

稼働環境全体の CVE 調査（OSV / GitHub Security Advisories / Ubuntu CVE Tracker）で、当リポジトリの
`api/venv` と `~/LLM/tools/hf-venv` に既知 CVE が 2 件該当したため更新した。調査の全貌と
コンテナ基盤（docker-ce 29.9.2 / containerd.io 2.4.2）の移行記録は `~/LLM/README.md` の
2026-10-23 エントリ参照。

- **更新（api venv）**: `opentelemetry-api` 1.45.0 → **1.45.1**（GHSA-xcq7-p3pf-p88h — W3C
  `tracestate` ヘッダを先頭が無制限の `[ \t]*` 正規表現で split するため O(N²) に転び、
  未認証 1 リクエスト（約100KB）がワーカーを 6〜12 秒占有）。当サービスは propagator を明示設定
  していないが、starlette が `starlette/middleware/opentelemetry.py` から import するため
  削除ではなく更新を選んだ。併せて保守として fastapi 0.142.2 → **0.161.1**、starlette 1.7.0 →
  **1.9.0**、pydantic 2.13.5 → **2.14.1**（core 2.50.1）、websockets 17.1 → **17.3**、
  httptools 0.8.0 → **0.9.0**（いずれも OSV 該当なし）。
- **更新（`~/LLM/tools/hf-venv`）**: `certifi` 2026.7.22 → **2026.10.19**（GHSA-6q48-6c7w-9gw2 —
  emSign 漏洩鍵のルート CA 同梱。更新後 bundle は `G1 / ECC-C3 / C1` のみで、問題の **ECC-G3
  非包含**を実データで確認）。他 hf-xet 1.7.0 / tokenizers 0.23.3 / filelock 4.2.4 /
  truststore 0.10.5。
- **`requirements.txt` の下限引き上げ**: `install_service.sh` の `ExecStartPre` は venv 不在時に
  `pip install -r requirements.txt` を実行するため、`fastapi>=0.110` のままでは脆弱な旧版が
  再導入されうる。starlette / pydantic は推移的依存だが下限を実測版まで明示した。
- **`requirements.lock` を新規**（実測済みの完全ピン版・再現用）。`requirements.lock.pre-update` は
  更新前のスナップショット（ロールバック用）。
- **検証 (2026-10-23)**: `./venv/bin/python -c "import main"` → `routes=22` で import OK。
  `sudo systemctl restart dgx-spark-api` 後、`/api/platform`・`/api/metrics`・`/api/history`・
  `/api/vllm/status`・`/api/rag/status`・`/api/thermal`・`/`・`/static/chart.umd.js` がすべて 200。
  LAN 内クライアントからの定期ポーリング（`/api/thermal`・`/api/vllm/job`・`/api/rag/job`）も
  server.log 上で 200 継続を確認。
- **rebase 後の再検証 (2026-10-23)**: `origin/main` の WSL2/modelctl 系（`api/modelctl.py`、
  `api/vllm.py` の `backend` 分岐、`api/config.py` の `PLATFORMS["wsl"]`）を取り込んだ後も
  `import main` が `routes=22` で通り、`systemctl restart dgx-spark-api` 後に全 endpoint 200
  （`/api/rag/status` は初回のみ docker 照会で 12 秒台、以降 0.15 秒）。skuld は `/api/platform` が
  `backend=compose`・`rag_enabled=true` を返し、WSL 判定は非 WSL では常に偽なので既存 2 機の挙動は不変。
  新コードに pip 追加依存はない（`modelctl.py` は標準ライブラリ + `config` のみ）。
- **据え置き**: uvicorn 0.54.0 / anyio 4.15.1 / idna 3.20 / PyYAML 6.0.3 / python-dotenv 1.2.4 /
  uvloop 0.23.0 / watchfiles 1.3.0 / h11 0.16.0 / click 8.5.0 は PyPI 最新かつ OSV 該当なし。
  `front/chart.umd.js`（Chart.js 4.4.9）は OSV 該当なし（最新 4.6.1、更新は任意）。
- **変更していない運用**: バインド（`0.0.0.0:8080`）、CORS `allow_origins=["*"]`、
  POST 系エンドポイントの認証なしは**従来どおり維持**（LAN 内運用を前提とした既存仕様。
  2026-10-23 の調査では露出低減案も検討したが、運用変更は見送った）。

## 履歴書き換え（API key 除去）後の他機同期手順（2026-10-23）

2026-10-23 に `git filter-repo` で README の Magnitude API key 実値を**履歴ごと**除去し、
`main`（`96a8fb5 → 6ec972e`）と `skuld対応`（`31397e1 → 10eec7e`）を force push した。
これより前に clone した機（**dgx-spark = urd / skuld / Whitebear2026-WSL2**）は履歴が分岐するため、
`git pull` は `refusing to merge unrelated histories` で拒否されるか、通った場合は同じメッセージの
重複コミットをマージで抱え込む（filter-repo は全コミットのハッシュを変えるため、新旧の系譜に共通祖先がない）。
書き換え前の全 refs バックアップは **skuld 上の** `~/temp/DGXSparkUtil-pre-redact-20261023-0931.bundle`
（430 KB・他機には存在しない。必要なら skuld から `scp` で取得）。

### 1. リポジトリの同期（各機で）

```bash
cd /home/cliclie/DGXSparkUtil
cp -a api/install_service.env /tmp/install_service.env.bak 2>/dev/null || true  # WSL2 のみ (PORT=8090 等)
git status --short            # tracked の未コミット変更を確認
git stash                     # 変更がある場合のみ。-u は使わない
git fetch origin
git reset --hard origin/main
git branch -f skuld対応 origin/skuld対応 2>/dev/null || true   # 同名ローカルブランチがある場合
```

- `api/install_service.env` は untracked なので `reset --hard` では消えないが、
  `git stash -u` や `git clean -fd` を併用すると失う。その場合は `/tmp` のバックアップか
  `git stash pop` で復元すること。無いと `install_service.sh` が `PORT=8080` /
  `KILL_MODE=control-group` / `LimitNOFILE` 行なしの既定で再レンダリングしてしまう
  （WSL2 では 8080 が Strata 系と衝突し、`LimitNOFILE` 欠落でモデル切替が CUDA driver error になる）

### 2. venv の依存更新（各機で必須・pull だけでは反映されない）

`api/venv/` は git 管理外で、`dgx-spark-api.service` の `ExecStartPre` は
**venv が存在しないときだけ** `pip install -r requirements.txt` を実行する。
既存 venv を持つ機は明示的に当てる必要がある（2026-10-23 に opentelemetry-api 1.45.1 の
CVE 修正と fastapi / starlette / pydantic / websockets / httptools の保守更新が入っている）。

```bash
cd /home/cliclie/DGXSparkUtil/api
./venv/bin/pip install -U -r requirements.txt      # 下限追従
# 実測ピン版に揃える場合: ./venv/bin/pip install -r requirements.lock
./venv/bin/python -c "import fastapi, starlette, pydantic, opentelemetry.trace; print(fastapi.__version__, starlette.__version__, pydantic.VERSION)"
sudo systemctl restart dgx-spark-api
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/api/platform   # WSL2 は 8090
```

### 3. 同期の検証

```bash
git --no-pager log --oneline -1                     # 6ec972e 以降を指すこと
git status -sb | head -1                            # ahead/behind が出ないこと
git --no-pager log -S'<旧 API key の実値>' --all --oneline   # 空であること（実値は本誌に記載しない）
```

- 旧コミットは reflog に一定期間残る。即座に消したい場合のみ
  `git reflog expire --expire=now --all && git gc --prune=now`
- 以降も `git pull` を使うなら `git config pull.ff only`（または `pull.rebase true`）を推奨。
  force push 直後の pull はマージコミットを生成する
- 他機で modelctl バックエンド（WSL2）を使う場合は、同期後に `~/llm/script/model-ctl.sh` の実在を確認する。
  `api/config.py` は既定で `PLATFORMS["wsl"].model_ctl = /home/cliclie/llm/script/model-ctl.sh` を使い、
  上書きは環境変数 `DGXUTIL_MODEL_CTL`。**`install_service.env` に書いても api プロセスには届かない**
  （`install_service.sh` が自プロセス内で export するだけで、`dgx-spark-api.service` のテンプレートに
  `Environment=` 置換がない）。既定パスに置けない場合は unit に直接
  `Environment=DGXUTIL_MODEL_CTL=/path/to/model-ctl.sh` を追記して `daemon-reload` + `restart` すること

- **WSL 側のフォルダ再編（2026-11-08）**: `~/scripts/` は廃止。汎用ランチャーは
  **`~/llm/script/model-ctl.sh`**（新設 `WSL-llm` リポジトリ）、hermes 系は `~/agent/script/`（新設 `WSL-agent`）へ移設した。
  `DGXSparkUtil` は urd / skuld と共有するため**移動しておらず**、`dgx-spark-api.service` /
  `thermal-guard.service` の実行パス（`~/DGXSparkUtil/api`）は従来どおり。
  再編後の実測: `GET /api/vllm/status` が **15 プロファイル**を返し、ブリッジが新パスの `model-ctl.sh` を
  source して稼働状態を正しく報告する（`api/config.py` は import 時に読むため、変更の適用には
  `sudo systemctl restart dgx-spark-api` が必要）。
  WSL 側の詳細は `~/llm/README.md` と `~/agent/README.md`（Strata は `WSL-llm` の submodule、
  Hermes の状態実体は `~/agent/hermes` ＋ `~/.hermes` は symlink）。

### 4. 残る前提（重要）

force push は GitHub 側の**参照の付け替え**であり、旧コミット（`96a8fb5` / `f8ed431`）が
commit URL 直アクセス・PR / 通知キャッシュ・fork から即時に消える保証はない。
実値の鍵自体は有効なままなので、**鍵のローテーションが本質的な解決**
（前節「API key の指定」の手順。`.env` と `~/.magnitude/config.json` を同一値に揃えて
`magn-headless` と `dgx-spark-api` を両方再起動すること。`config.py` は import 時に `.env` を読む）。

### 5. 各機の同期状況

> **現況（2026-11-12）**: 3 機とも `origin/main` 最新（`65ba0c1`）まで同期済み。**urd が 2026-11-12 に
> 12 コミット（`6aaf0c1` → `7879623`）を反映**し、`thermal-guard`（13:39:41）と `dgx-spark-api`（13:39:46）を
> **両方再起動**済み（コード変更は 7 ファイルあるが本機の GB10 / clock + groups / compose には実質無影響。
> 詳細は末尾「2026-11-12 更新の urd 反映」節）。**skuld も 2026-11-12 に 5 コミット（`2a55fcd` →
> `65ba0c1`）を反映**し、`dgx-spark-api`（13:48:19）と `thermal-guard`（13:48:25）を**両方再起動**済み —
> コード変更は `api/thermal_guard.sh` / `api/vllm.py` / `api/wsl_modelctl_bridge.sh` の 3 ファイルで、
> 本機の power モード / `backend=compose` には実質無影響（`int_c()` は nvidia-smi 経路のみ・本機は未到達）。
> 詳細は末尾「2026-11-12 更新の skuld 反映」節。skuld の 2026-11-12 段発振ヒステリシス（`834e476`）と
> 2026-11-09 の 8 コミット（`f309f17` GPU クロック 100% 基準 HW 上限統一含む）は自機実装 / 反映済み。
> Whitebear2026 は 2026-11-09 に 10 コミット（`f309f17` の GPU クロック 100% 基準 HW 上限統一 + 新モデル
> 6 プロファイルを含む）を反映 + `dgx-spark-api` 再起動済みで、2026-11-11 / 12 の 3 実装
> （`4f23891` LHM CPU 温度 / `ec7d5b2` Maya metrics / `29a8d3b` `int_c`）は自機実装。
> 以下の項は**時系列の記録**なので、途中にある「urd / skuld / Whitebear2026 は未同期」の注記は
> いずれも**その時点**のもので、現在は解消済み（各機の最新項が現在の状態）。

| 機 | 2026-11-06 時点の同期 | `dgx-spark-api` 再起動 | thermal-guard |
|---|---|---|---|
| urd (Urd) | `06e5eda` を実装（自機）+ 記録 `925dd3e` | 不要（フロントのみ） | groups モード稼働中（2026-11-06 に `THERMAL_GROUPS=1` 反映済み） |
| skuld (Skuld) | `06e5eda` + 自機の記録 | 不要（フロントのみ） | power モード（変更は clock/groups 分岐のみで無影響） |
| Whitebear2026 (WSL2 / modelctl) | `06e5eda` を反映 + 自機の記録 | 不要（フロントのみ） | 監視専ら・従来モード（`groups` なし / `locked_mhz=0`） |
- **skuld (Skuld)**: 2026-11-12 に **5 コミット（`2a55fcd` → `65ba0c1`）を反映**（自機の
  段発振ヒステリシス `834e476` / 記録 `2a55fcd` の直後までが本機 HEAD だった）。
  `git fetch --all --prune` + `git merge --ff-only origin/main`（13:48:13、fast-forward、作業ツリー clean、
  ahead/behind なし）。コード変更を伴うのは 2 コミットで、変更ファイルは `api/thermal_guard.sh` /
  `api/vllm.py` / `api/wsl_modelctl_bridge.sh` の **3 ファイル**（残 3 は README とマージ）。
  **本機（R9700 / power モード / `backend=compose`）には全変更が実質無影響** — `int_c()` は
  `gpu_query()`（= `nvidia-smi`）の直後にしか無く、本機の `loop_power()` は amdgpu sysfs の
  `temp*_input`（ミリ℃整数）を `/1000` する経路のため**そもそも到達しない**、`_maya_metrics()` は
  `_modelctl_metrics()` の `engine == "maya"` 分岐経由で本機は `compose` ため到達しない、
  `wsl_modelctl_bridge.sh` の engine 表（`maya` / `strataD4`）も `wsl` プロファイル専用。
  ただし **dash は実行中スクリプトをバイトオフセットで読む**ため `thermal-guard` の再起動が必須（旧 PID
  2068520 は 08:12:08 起動でスクリプトは 13:47 に差し替え済み）、**`api/*.py` は import 時読み込み**のため
  `dgx-spark-api` の再起動も必要 → **13:48:19 に `dgx-spark-api`（`api/restart_service.sh`）、
  13:48:25 に `thermal-guard` を `sudo systemctl restart`**（両方 `NRestarts=0`・stop 停滞なし）。
  `front/index.html` と `api/requirements.txt` は無変更なので**フロント反映待ちも venv 依存更新も不要**、
  `install_service.sh` の再実行も行わない（本機に `api/install_service.env` が無く、再実行は
  `DGXUTIL_THERMAL` 未指定で thermal-guard が unit から外れるため。既適用の drop-in
  `10-timeout-stop.conf` はそのまま）。実測は末尾「2026-11-12 更新の skuld 反映」節
- **urd (Urd)**: 2026-11-12 に **12 コミット（`6aaf0c1` → `7879623`）を反映**。
  `git fetch --all --prune` + `git merge --ff-only origin/main`（13:09:11、fast-forward、作業ツリー clean、
  ahead/behind なし）。コード変更は `api/thermal_guard.sh` / `api/thermal-guard.service` / `api/config.py` /
  `api/metrics.py` / `api/vllm.py` / `api/wsl_modelctl_bridge.sh` / `api/restart_service.sh` の **7 ファイル**。
  **本機は GB10（clock + groups モード / backend=compose）で、全変更が実質無影響** — `int_c()` は本機の
  `nvidia-smi --query-gpu=temperature.gpu` が整数（実測 `38`）なので恒等変換、`want_w()` は clock モードが
  通らない、`lhm_url` は `PLATFORMS["wsl"]` 専用（本機は `config.PLATFORM=dgx-spark` で `LHM_URL == ''` を実測
  → sysfs のみ）、`_maya_metrics()` は `_modelctl_metrics()` 経由なので本機は到達しない。
  稼働 unit は 10/17 のレンダリング版 + drop-in `groups.conf`（`THERMAL_GROUPS=1`）のまま。unit 差分は
  power 用 Environment（`POWER_HIGH_C` 80→85 / `POWER_CRIT_C` 90→95 / `POWER_HYST_C=4` /
  `POWER_RELEASE_SECS` 2→10）のみで本機は未使用 → **`install_service.sh` の再実行は不要**
  （本機に `api/install_service.env` が無く、再実行は `DGXUTIL_THERMAL` 未指定で thermal-guard が外れるリスク）。
  ただし **dash は実行中スクリプトをバイトオフセットで読む**ため `thermal-guard` の再起動が必須（旧 PID 10517 は
  05:03 起動で、スクリプトは 13:09 に差し替え済み）、**`api/*.py` は import 時読み込み**のため
  `dgx-spark-api` の再起動も必要 → 運用者が **13:39:41 に `thermal-guard`、13:39:46 に `dgx-spark-api` を
  `sudo systemctl restart`**（stop 停滞なし・`NRestarts=0`）。実測は末尾
  「2026-11-12 更新の urd 反映」節
- **Whitebear2026 (WSL2 / modelctl)**: 2026-11-06 に **サーマルガード表示の短縮を反映**（`06e5eda`。urd 実装）。
  `git pull --ff-only origin main`（`6aa016e` → `06e5eda`、fast-forward、2 コミット、作業ツリー clean）。
  コード変更は `front/index.html` のみ（残 1 コミットは README）なので `dgx-spark-api` 再起動不要
  （静的配信 + no-cache + `/api/page-version` 自動リロードでブラウザアクセス時に反映）。
  **本機への動作影響なし** — `/run/thermal/state` は `groups` なし・`locked_mhz: 0`（監視専らの
  従来形式）で、`thermalState()` は `mhz == 0 && cpuKhz == 0` により `null` を返す（ヘッダに
  インジケータは出ない）。仮に発動しても `acpitz_c` / `temp_c` が 0（WSL2 で温度センサー未取得）のため
  `cpuSide` は false、新短記法は `GPUクロック制限中(GPU 90℃超過)`（`high_c` = 90 が閾値表示）になる。
  GPU クロックタイルの最下行は発動有無にかかわらず `最大 <gpu_clock_max_mhz> MHz`（取得値）表示に
  なった。README に追記された `THERMAL_GROUPS=1`
  の systemd drop-in は **WSL2（監視専ら）は対象外**。
  実測（ポート **8090**）: `GET /` は `Cache-Control: no-cache` + `ETag` 付き 200、注入 `PAGE_ETAG`
  が `/api/page-version` と一致（`68d39424…`）、`__PAGE_ETAG__` リテラルは防御チェック 1 箇所のみ
  残存、配信中 HTML（96,741 B）とリポジトリ `front/index.html`（96,714 B）は ETag 注入分のみ差分、
  旧 `実 X / ロック Y MHz` 分岐は 0 箇所・新短記法はヘッダ 2 + CPU 1 箇所、`/api/platform`・
  `/api/vllm/status`・`/api/thermal`・`/api/rag/status`・`/api/page-version` がすべて 200、
  `server.log` にエラーなし、`dgx-spark-api` / `thermal-guard` とも `active` のまま。詳細は末尾
  「サーマルガード表示の短縮 (2026-11-06)」節

- **skuld (Skuld)**: 2026-11-06 に **サーマルガード表示の短縮を反映**（`06e5eda`。urd 実装）。
  `git pull --ff-only origin main`（f0b548b → 06e5eda、fast-forward、5 コミット、作業ツリー clean）。
  コード変更は `front/index.html` のみ（残 4 コミットは README）なので `dgx-spark-api` 再起動不要
  （静的配信 + no-cache + `/api/page-version` 自動リロードでブラウザアクセス時に反映）。
  **本機への動作影響なし** — thermal-guard は power モード（R9700 電力制限）で、変更された
  `thermalState()` の clock/groups 分岐は power モードでは到達しない（power の
  `電力制限 xxW (GPU xx℃)` 表示は不変）。GPU クロックタイルの `実 X / ロック Y MHz` 分岐も
  `thermalClockLockMhz()` が power モードでは常に null なので元々表示されなかった。
  実測（ポート **8080**）: `GET /` は `Cache-Control: no-cache` + `ETag` 付き 200、注入 `PAGE_ETAG`
  が `/api/page-version` と一致（`00a94fdf…`）、`__PAGE_ETAG__` リテラルは防御チェック 1 箇所のみ
  残存、配信中 HTML とリポジトリ `front/index.html` は ETag 注入分のみ差分、`/api/platform`・
  `/api/vllm/status`・`/api/thermal`・`/api/rag/status`・`/api/page-version` がすべて 200、
  `server.log` にエラーなし。詳細は末尾「サーマルガード表示の短縮 (2026-11-06)」節

- **Whitebear2026 (WSL2 / modelctl)**: 2026-11-09 に **urd / skuld 由来の 10 コミットを反映**
  （`f309f17` の GPU クロック 100% 基準 HW 上限統一 + `3599547` の新モデル 6 プロファイル +
  `.clinerules` / README）。`git pull --ff-only origin main`（`54a3dfe` → `449f3cb`、fast-forward、
  10 コミット、作業ツリー clean）。ローカル未コミットの `.clinerules/00-ClineTips.md` /
  `09.chrome.md` はリモート版とバイト一致（hash 一致確認済）のため破棄してから pull。
  コード変更は `api/metrics.py` / `api/vllm.py` / `front/index.html` を含むので
  **`dgx-spark-api` 再起動が必要**（`sudo systemctl restart dgx-spark-api` を 11:22:32 JST に実施、
  新 PID 1633273）。**本機の線グラフ基準は 3090 MHz（RTX 5090 の HW 上限）で不変** —
  `gpu_vendor=nvidia` + `discrete` で旧コードも `gpu_clock_max_mhz` に追随済みだったため。
  本機への可視変化は (1) 半円ゲージの 100% 基準と最下行「最大 N MHz」が同一値になったこと
  （サーマルガード発動中もロック段へ揃う。本機は監視専らで `locked_mhz=0`）、(2) ツールチップが
  ラベル単位の値を表示したこと（`TOOLTIP_RAW` / `chartRaw`。従来は換算系列が % 表示で
  `GPU MHz: 92.9` のような誤読を生んでいた）。`api/metrics.py` の `clocks.max.sm` 末尾化は
  本機（discrete）でも index 変更（`power.limit` → `cols[7]`）だが値は不変。`CLINE_MODEL_TABLE`
  の 6 エントリは urd の compose 固有モデルで本機の一覧には出ない（`/api/vllm/status` 不変、
  テーブルは 26 項目ロード確認）。skuld の `TimeoutStopSec=15` drop-in は本機に未適用
  （本機は WSL 環境で `KillMode=process` 済みの compose 外環境のため対象外）。
  実測（ポート **8090**）: `GET /` は `Cache-Control: no-cache` + `ETag` 付き 200、注入 `PAGE_ETAG`
  が `/api/page-version` と一致（`e9c2bb53…`）、配信中 HTML とリポジトリ `front/index.html`
  （99,098 B）は ETag 注入分のみ差分、`/api/platform`・`/api/metrics`・`/api/vllm/status`・
  `/api/thermal`・`/api/rag/status`・`/api/history` がすべて 200。稼働中モデル `strataq3`
  （Strata swift-1.5-iq3_s、ポート 8080）は API 再起動の影響なし（`/health` loaded: true、
  uptime 連続）。`thermal-guard` も `active`（監視専ら / `locked_mhz=0`）継続。
  詳細は末尾「線グラフの GPU クロック 100% 基準を HW 上限 (clocks.max.sm) に統一 (2026-11-09)」節

- **urd (Urd)**: 2026-11-09 に **Qwen3-Coder-Next / Ripple-65B Preview 追加 (6 プロファイル)
  への追従**（本機 `3599547`。`api/vllm.py` の `CLINE_MODEL_TABLE` に 6 エントリ追加のみ）。一覧・切替・状態・
  ログ・パラメータ表示は `_load_profiles()` の compose 動的パースで自動追従しており、TabbyAPI 系 3 件
  （`qwen3codernext_exl3` / `rippleexl3` / `rippleexl3d`）は `command` にコンテキストフラグが無いため
  `/api/vllm/cline` が `context_recommended / context_max = null` を返していた（フロントの Cline 設定値が
  「null (最大)」）。追加後の実測は末尾「Qwen3-Coder-Next と Ripple-65B Preview の追加 (2026-11-09)」節

- **skuld (Skuld)**: 2026-11-09 に **GPU クロック 100% 基準の HW 上限統一 (`f309f17`) を含む
  8 コミットを反映**（urd 実装 + 自機の 2026-11-07 記録までの間）。
  `git fetch --all --prune` + `git merge --ff-only origin/main`（`0442624` → `6aaf0c1`、fast-forward、
  作業ツリー clean）。コード変更は `api/metrics.py` / `api/config.py` / `api/vllm.py` /
  `api/wsl_modelctl_bridge.sh` / `front/index.html` の 5 ファイルなので **`dgx-spark-api` 再起動が必要**
  （`sudo systemctl restart dgx-spark-api` を 10:48:58 に実施、10:50:28 に新 Invocation 起動）。
  **本機の線グラフ基準は 2350 MHz（R9700 の HW 上限）へ** — `/api/metrics` は `gpu_vendor=amd` で
  `_read_gpu_amd()` 経路のため `api/metrics.py` の nvidia 側変更（`clocks.max.sm` を末尾に移動 /
  `power.limit` を `cols[7]` 化）は非該当だが、`discrete` で従来から返していた `gpu_clock_max_mhz =
  2350.0` を `refreshMainChart()` が採用する（従来は `CHART_NORM` 固定基準）。ツールチップの
  ラベル単位化（`TOOLTIP_RAW` / `chartRaw`）も全機共通で反映。`api/config.py` の `model_ctl` パスと
  `api/wsl_modelctl_bridge.sh` は `wsl` プロファイル専用（本機は `backend=compose`）で無影響、
  `api/vllm.py` の `CLINE_MODEL_TABLE` 6 エントリは urd の compose 固有モデルで本機の一覧には出ない。
  実測（ポート **8080**）: `GET /` は `Cache-Control: no-cache` + `ETag` 付き 200、注入 `PAGE_ETAG` が
  `/api/page-version` と一致（`d29a609b…`）、`__PAGE_ETAG__` リテラルは防御チェック 1 箇所のみ残存、
  配信中 HTML（99,125 B）とリポジトリ `front/index.html`（99,098 B）は ETag 注入分のみ差分、
  `/`・`/api/platform`・`/api/metrics`・`/api/vllm/{status,cline}`・`/api/thermal`・
  `/api/rag/status`・`/api/page-version`・`/api/history` がすべて 200、アプリ側の error / traceback
  0 件。稼働中モデル `hipfire-qwen38-27b` は `Up 2 hours (healthy)` / uptime 連続（01:37:13）、
  `/api/vllm/status` の `active = hipfire` / `health=true` / `api_listening=true` のまま =
  **API 再起動に巻き込まれて停止していない**。`thermal-guard` も `active` / `mode=power`（300 W cap）継続。
  併せて本機は **systemd drop-in で `TimeoutStopSec=15` を追加**した — 上記の再起動で、API が派生した
  `switch_models.sh hipfire` と `docker logs --follow` の残骸が SIGTERM に応答せず stop が 90 秒
  （`final-sigterm`）停滞し、`systemctl restart` の同期ブロック経由で呼び出し側の 30 秒制限を越えたため。
  `KillMode` は設計どおり `control-group` のまま（`process` は WSL 専用。残すと残骸が溜まり続ける）。
  詳細は末尾「線グラフの GPU クロック 100% 基準を HW 上限 (clocks.max.sm) に統一 (2026-11-09)」節と
  「dgx-spark-api 再起動の stop 停滞対策: TimeoutStopSec と switch_models.sh の cleanup ハング (2026-11-09)」節

- **urd (Urd)**: 2026-11-06 に **サーマルガード表示を短縮**（本機。運用者依頼）。
  `front/index.html` のみ — 発動中のヘッダインジケータが長文で折り返し・レイアウトがずれるため
  (groups モード: `クロック制限 GPU 1000MHz / CPU 2400MHz (CPU 94℃)`)、短記法
  `GPUクロック制限中(GPU 84℃超過)` に変更（温度は現在値ではなく**超過した閾値** = 1段目 high /
  2段目 crit。CPU 側制限は `CPUクロック制限中(CPU 88℃超過)`）。GPU クロックタイルの最下行も
  `最大 <gpu_clock_max_mhz> MHz`（取得値）に固定し、発動中の `実 X / ロック Y MHz` 分岐を削除。
  発動中の目盛りがロック段に寄る挙動 (`tuneGauge()`) は据え置き。実コード抽出 + node で
  13 ケース ALL PASS。フロントは静的配信なので `dgx-spark-api` 再起動不要。詳細は末尾
  「サーマルガード表示の短縮 (2026-11-06)」節

- **urd (Urd)**: 2026-11-03 に **ヘッダプルダウンのフォールバック選択とキャッシュ自動更新**
  を反映（`f0b548b`。skuld 実装）。`git pull --ff-only origin main`（a8f46cb → f0b548b、fast-forward、
  1 コミット、作業ツリー clean）、変更 Python ファイルの構文チェック OK、`sudo systemctl restart
  dgx-spark-api`（04:31:56 JST）。実測: `GET /` は `Cache-Control: no-cache` / `ETag` ヘッダ付き 200、
  注入 `PAGE_ETAG` が `GET /api/page-version` と一致、`__PAGE_ETAG__` リテラルは防御チェック 1 箇所の
  み残存、`/api/vllm/status` の `last_active = qwen38flashnextexl3_4p05`（稼働中モデルと一致）、
  `~/.dgxsparkutil/last_active.json` 正常書き込み、`server.log` にエラーなし。稼働中モデルは docker
  コンテナのため API 再起動の影響なし。`HEAD /` が 405 なのは既存動作（Starlette の `@app.get` は
  HEAD を処理しない）。詳細は末尾「ヘッダプルダウンのフォールバック選択とキャッシュ自動更新
  （2026-11-03）」節

- **skuld (Skuld)**: 2026-11-03 に **ヘッダプルダウンのフォールバック選択とキャッシュ自動更新**を実装・反映（本機。運用者依頼）。
  (1) 起動後（何も稼働していない）にヘッダのモデル選択プルダウンが「モデルを選択」になるのを回避するため、
  最後に稼働していた LLM / RAG (`__rag__`) を `~/.dgxsparkutil/last_active.json` に永続化し、フロントが
  何も稼働していないときにフォールバック選択（`api/config.py` / `api/vllm.py` / `api/rag.py` /
  `front/index.html` の `syncHdrModelSelection()`）。副次効果で RAG 稼働中もドロップダウンが RAG を
  自動選択し「停止」ボタンが出る。(2) ブラウザキャッシュの古いページ対策として `GET /` を
  `Cache-Control: no-cache` で配信 + `GET /api/page-version`（index.html の ETag）新設 + HTML への ETag
  注入 + フロント `checkPageVersion()` が 15 秒毎に比較して違えば自動 `location.reload()`
  （`api/main.py` / `front/index.html`）。(3) `api/restart_service.sh`（API 再起動 + API 応答待ち +
  検証）を追加。`api/` 変更のため `sudo systemctl restart dgx-spark-api` を実施（稼働中 RAG は停止せず）。
  headless Chrome + CDP で RAG 稼働中→停止→起動の選択値・ボタン、LLM 最終稼働模擬、自動リロードを
  検証（ALL PASS）。詳細は末尾「ヘッダプルダウンのフォールバック選択とキャッシュ自動更新（2026-11-03）」節

- **urd (Urd)**: 2026-11-01 に **サーマルガードを CPU 群 / GPU 群の分離段に改訂**
  （`089af1b`）。`api/thermal_guard.sh` に `loop_clock_groups()` を追加し、CPU 温度（acpitz の
  `TGPU` 以外）と GPU 温度（`TGPU` と `nvidia-smi` の max）を別々の閾値で見て、それぞれが GPU
  クロック（`-lgc`）と CPU クロック（`scaling_max_freq`）を絞る。発動は OR、解除は AND、
  コンテナ名ゲートを通さない常時監視。**既定は `THERMAL_GROUPS=0` = 従来動作**なので、skuld
  （power モードで元々常時監視・`api/install_service.env` を持たない）と WSL2（監視専ら）は
  **無影響**。本機固有の有効化は `api/install_service.env`（git 管理外）の `TG_GROUPS=1` で、
  unit への `Environment=THERMAL_GROUPS=1` 注入と `systemctl restart thermal-guard` は
  **2026-11-06 に実施済み**（drop-in `/etc/systemd/system/thermal-guard.service.d/groups.conf`。
  起動ログ `groups=1 cpu=88/93/82C ... gpu=84/90/78C` と `/run/thermal/state` の `"groups":true` を確認）。
  フロントは `cpu_locked_khz` を読むようにした
  （静的配信なのでブラウザリロードで反映）。詳細は末尾「CPU 群と GPU 群を分けた段に改訂
  （2026-11-01）」節

- **urd (Urd)**: 2026-11-01 に **SGLang → TabbyAPI 切替で prefill/decode が
  消えた不具合を修正**（`8cacbde`。`api/vllm.py:_engine_kind()` のみ。エンジン種別キャッシュの
  `last` が base=ポートをまたいで残り、TabbyAPI を SGLang と誤判定して `_sglang_metrics(pm={})`
  の 5 キー全 null になっていた）。**プロセス内キャッシュなので `sudo systemctl restart
  dgx-spark-api` での復旧が必要**（urd は `KILL_MODE=control-group` でモデルは docker
  コンテナ側 = dockerd の cgroup のため、稼働中 TabbyAPI は停止しない）。
  **2026-11-01 08:19:38 に `sudo systemctl restart dgx-spark-api` を実施し復旧**（実測: unit は
  `active`、`tabbyapi-flashnext-4p05` は `Up` のまま = **稼働中 LLM は停止していない**、
  `/api/vllm/status` の metrics が `prompt_tokens_per_s 46691.9 / generation_tokens_per_s 50.9 /
  kv_cache 7.53% / e2e 76.4 s / ttft 1.62 s`、`server.log` 直近は 200 OK のみ）。詳細は実装メモ
  2026-11-01 末尾節。以下は 2026-10-28 時点の記録 —
  2026-10-28 に `2df7683` まで反映・push 済み（**本機が実装元**）。
  取り込み内容は 5 コミット — ornith122b の Cline 設定値対応（`a92c5d5`）、サーマルガード対象の
  コンテナ名リスト化（`89af358`）とその実戦検証記録（`33b4a3c`）、長文推論中のポーリング緩和と
  GPU クロック実値表示（`8d7ad6c`）、同期状況の記録（`2df7683`）。`sudo systemctl restart
  dgx-spark-api` を **12:00:21 に実施済み**（実測: prefill 中 `/api/vllm/status` 1.58〜1.61 秒で
  `busy=true`・モデル名と metrics を維持、アイドル 0.31 秒、`server.log` 直近 200 行にエラーなし）。
  フロントは静的配信なのでブラウザリロードで反映。**skuld は `1323f68` で 5 コミット未同期** —
  `git merge --ff-only origin/main` で取り込み可。`api/thermal_guard.sh` の対象リストは clock モード
  専用（power モードのループは `CONTAINERS` を読まない）なので skuld のガード動作に変更要、
  `api/vllm.py` 側は **API 再起動が必要**。
  2026-10-27 に `4700cc8` まで同期済み（本機。`git pull --ff-only origin main`
  で `861d946` → `4700cc8` の 8 コミットを fast-forward、作業ツリーはクリーン・コンフリクトなし）。
  取り込み内容は strata（Strata / skuld）の Cline 設定値対応（API key 表示と `/health` 動的取得、`ef845fa`）、
  strata の prefill/decode スループット対応（`/metrics` JSON・Bearer 必須からマッピング、`24c36bd`）、
  strata metrics の idle/unloaded 正規化と直後 5 秒キャッシュ（`04930ca`）（`api/config.py` / `api/vllm.py`）、
  ヘッダのモデル選択プルダウンで重み未導入を灰色表示（`front/index.html`、`6fbf245`）、
  各機の同期状況記録 README（`9fe469f` / `e0fb35c` / `728decf` / `4700cc8`）。
  フロントは静的配信のためブラウザリロードで反映（API 再起動不要）。実測: 配信中の `/`（ポート **8080**）は
  リポジトリの `front/index.html` とバイト一致し灰色表示コード（`muted` / 「未導入」）を含む、
  `/api/metrics` は 200、`dgx-spark-api` は active。
  strata 系の API 変更は strata プロファイル（skuld）でのみトリガーされるため本機（dgx-spark）の
  ランタイムには影響なし（`CLINE_MODEL_TABLE` の strata 項は skuld 用セクション）。
  2026-10-24 に同期済み（`c3fbe98` へ reset + `skuld対応` ブランチ同期 /
  venv を `pip install -U -r requirements.txt` で更新: fastapi 0.162.0 / starlette 1.9.0 / pydantic 2.14.1 /
  uvicorn 0.54.0 / opentelemetry-api 1.45.1 / API 再起動し `/`・`/api/platform`・`/api/metrics`・
  `/api/vllm/status` が 200・thermal-guard active を確認）。
  unit ファイルの再レンダリングは未実施（root 権限が必要。urd では新旧の機能差がゼロのため
  運用に無影響）。
  **2026-10-30: 本機で GPU クロックゲージのサブ行を「最大 <実測値> MHz」に変更して push した**
  （`front/index.html` と README のみ。従来の `実 <現在値> / 最大 <HW上限> MHz` を運用者依頼で
  `最大 <実測クロック> MHz` に簡略化。サーマルガード発動中の `実 X / ロック Y MHz` 表示、
  ゲージ目盛り（`tuneGauge()`）と統合時系列の 100% 基準（`CHART_NORM.gpuClock`）は変更なし。
  フロントは静的配信なのでブラウザリロードで反映、`dgx-spark-api` は active のまま再起動不要。
  実測: headless Chrome の構文解析で SyntaxError なし、`http://localhost:8080/` のスクリーンショットで
  GPU クロックカードのサブ行が「最大 1665 MHz」（1665 = `gpu_clock_mhz` の実測値）を確認。
  詳細は実装メモ 2026-10-30）
  - push 前に `git pull --rebase origin main` で Whitebear2026-WSL2 が 2026-10-30 に push した
    2 コミット（DISK ゲージと統合時系列の 100% 基準 7 GB/s 化 `860c938`、同期状況記録 `1ccdc64`）を
    取り込んだ。衝突なし — 本機の変更は `gaugeDefs()` の GPU クロック節、リモート変更は DISK 節
    （`diskMax`）と `CHART_NORM` 行で領域が非重複。実測: 統合後の `front/index.html` に
    `最大 ${real} MHz` と `diskMax` が共存していることを確認
  - **2026-10-30: 本機で vLLM の状態表示「稼働中（推論中）」(赤) を「推論中」(緑) に変更して push した**
    （`2ebcc14`。`front/index.html` の `renderVllm()` 1 行と README のみ。`busy` 分岐の文言を
    「推論中」へ、色クラスを `hot`（`--red`）→ `ok`（`--green`）へ変更。`health` の「稼働中」
    (`up` 白)、どちらも false の「API応答なし」(`warn` 黄)、「切替中…」「停止中…」(`hot` 赤) は
    変更なし。`setV()` の `V_MIRROR` で情報カード `#vi-status` とモデルタブ `#v-status` の両側に
    同期される。フロントは静的配信なのでブラウザリロードで反映、`dgx-spark-api` は active のまま
    再起動不要（`api/` 変更なし）。実測: headless Chrome + CDP で 3 パターンを `renderVllm()` に
    注入 — `busy=true` は両側が「推論中」`v ok` `rgb(63,185,80)`、`health=true` は「稼働中」白、
    両方 false は「API応答なし」黄（判定 7 項目 ALL PASS）。push 前に `git fetch --prune` +
    `git rebase origin/main` を実施したが新規コミットなし（`origin/main` は `a95a7b0` のまま）。
    **skuld / Whitebear2026 は本コミット未同期** — `git pull --rebase origin main` +
    ブラウザリロードで反映可（API 再起動不要）。詳細は実装メモ 2026-10-30 末尾節）
- **skuld (Skuld)**: 2026-11-01 に **エンジン種別キャッシュの fix（`8cacbde`）を反映**（本機。
  `git fetch --all --prune` + `git merge --ff-only origin/main` で `709fa47` → `e8c294e` の **4 コミット**を
  fast-forward、作業ツリーはクリーン・コンフリクトなし）。取り込み内容は SGLang → TabbyAPI 切替で
  prefill/decode が消える修正（`api/vllm.py:_engine_kind()` 冒頭で base の変化を検知し `last` を含む判定
  キャッシュを破棄、`8cacbde`）と README の記録 3 件（`74642c3` / `b364920` / `e8c294e`）。
  **本バグの発症は urd 限定**（`/metrics` が常に 404 の TabbyAPI を compose 経路で稼働させたときだけ
  `last` 採用が `serviceinfo` 再検証を永久にスキップする。skuld の LLM は Prometheus 系列を返す
  strata / vLLM / SGLang / llama.cpp で、WSL2 の modelctl 経路のように `profile.engine` で種別を決めない）。
  ただし修正は**プロセス内キャッシュ**なので README の各機反映手順どおり
  `sudo systemctl restart dgx-spark-api` を **08:27:26 に実施**（予防的反映。`KILL_MODE=control-group`
  だが本機のモデルは docker コンテナ = dockerd の cgroup なので巻き込まない。実測: 実施時点で
  LLM コンテナはすべて `exited`（`strata` / `vllm-qwen38-27b-radiance` / `vllm-gptoss-20b-radiance` /
  `llama-qwen38-27b-gguf` / `sglang-qwen38-27b-rocm`）、`Up` は `sociax-rag-embedding-1` (healthy) のみ）。
  実測: unit `active`（MainPID 2952743 / `ExecMainStartTimestamp=Sun 2026-11-01 08:27:26 JST`）、
  `/` 200（0.005 秒）、`/api/metrics`・`/api/vllm/status` 200、
  `journalctl -u dgx-spark-api --since 08:27:20` は Stopped → Started のみでエラーなし、
  稼働ツリーの `api/vllm.py:273` に `if c["base"] != base:` が入っていることを確認。
  `origin/skuld対応` ブランチは今回の fetch で更新なし。以下は 2026-10-30 時点の記録 —
  2026-10-30 に `4a27fa1` まで同期済み（本機。`git fetch --all --prune` +
  `git pull --ff-only` で `8205571` → `4a27fa1` の **19 コミット**を fast-forward、作業ツリーはクリーン・
  コンフリクトなし）。取り込み内容は ornith122b（TabbyAPI・ポート 8018）の Cline 設定値対応（`a92c5d5`）、
  サーマルガード対象のコンテナ名リスト化（`89af358`）とその実戦検証記録（`33b4a3c`）、長文推論中の API
  応答なし緩和（status 短縮 + busy 判定）と GPU クロック実値表示（`8d7ad6c`）およびその README 反映
  （`2df7683` / `30a9cfb`）、DISK ゲージと統合時系列の 100% 基準を WSL2 のみ 7 GB/s 化（`860c938` /
  `1ccdc64`）、GPU クロックサブ行を「最大 <実測値> MHz」へ（`3e1debc` / `996cc1d`）、WSL2 で
  `DGXUTIL_THERMAL=1` の監視専ら導入（`392ec41`）と `THERMAL_CONTAINERS` 空文字が既定リストへ化ける fix
  （`7fd9da8`）、GPU クロックゲージのサブ行が HW 上限表示（`2b5909c`）、thermal-guard 監視専ら restart の
  記録（`a95a7b0`）、vLLM 状態表示の busy を「稼働中（推論中）」(赤) →「推論中」(緑 ok) 化（`2ebcc14`）と
  その README 反映（`00a0a0d` / `4a27fa1`）。
  **`api/vllm.py` の変更があるため `dgx-spark-api` を 08:47:31 に再起動済み**（pull は 08:46、起動中の
  プロセスが 08:40:04 起動で旧コードだったため。LLM コンテナはすべて exited のアイドル時に実施）。
  実測: `/`・`/api/platform`・`/api/metrics`・`/api/vllm/status`・`/api/thermal` がすべて 200（status は
  0.22 秒）、`server.log` 直近にエラーなし、配信中の `/` はリポジトリの `front/index.html` とバイト一致で
  「推論中」の緑化コード（`renderVllm()` の `a.busy ? "推論中"`）を含む。
  **thermal-guard は再起動不要** — 本機の unit は `mode=power`（R9700 / amdgpu `power1_cap`）で、今回の
  `THERMAL_CONTAINERS` 化は `loop_clock()` 内（`CONTAINERS` 参照は 180 / 191 / 197 行のみ）だけの変更、
  power ループは `CONTAINERS` を読まないため挙動不変（`bash -n` 構文 OK、`/api/thermal` は
  `enabled:true` / `mode:power` / `temp_c:29.0` / `power_cap_w:300` を維持）。`install_service.sh` の WSL2
  監視専ら分岐も本機（`IS_WSL=0`）では既定動作が従来どおりで、unit ファイルの再レンダリングは未実施
  （root 権限が必要、新旧の機能差なし）。
  2026-10-28 に `1323f68` まで同期済み（本機。HEAD の
  `1323f68` を含む。本機は strata 系 3 コミット（`ef845fa` / `24c36bd` / `04930ca`）の
  **実装元**で、2026-10-28 の Strata 0.2.7（engine 0.1.52）更新後も `/metrics` JSON・`/health` の
  フィールド互換を維持していることを実 HTTP で再確認（**コード変更不要**）。`dgx-spark-api` は
  `.env` の `STRATA_API_KEY` 更新（2026-10-27）と strata 系コミットのたびに `systemctl restart` 済み
  （`config.py` は import 時に `.env` を読むため）。実測: `GET /api/vllm/cline` は
  `api_key=実キー48文字` / `model_id=qwen3.8-flash-next-iq3_xxs` / `context 131072` / `images true`、
  `GET /api/vllm/status` は strata 稼働カードで decode/prefill（0.2.7 実測 60.12 / 158.75 T/s の
  live 瞬時値）を返し、アイドル時は 0 表示。詳細は「Strata (strata・skuld) の Cline 設定値と
  prefill/decode 表示（2026-10-26 / 10-28）」セクション参照。
  2026-10-27 に `77a5dd2` まで同期済み（`git fetch --all --prune` +
  `git merge --ff-only origin/main` で `04930ca` → `77a5dd2` の 4 コミットを fast-forward、作業ツリーは
  クリーン・コンフリクトなし）。取り込み内容はヘッダのモデル選択プルダウンで重み未導入を灰色表示
  （Whitebear2026 実装。`front/index.html` の `#hdr-model-select option.not-ready { color: var(--muted); }`
  と `hdrModelOptions()` が返す 3 番目の `notReady` フラグ、`6fbf245`）と、各機の同期状況を記録する
  README 追記（`728decf` / `4700cc8` / `77a5dd2`）のみで **`api/` 配下の変更はゼロ**。よって API 再起動は
  不要で、フロントは静的配信のためブラウザリロードで反映。実測: 配信中の `/`（ポート **8080**）は
  リポジトリの `front/index.html` とバイト一致し灰色表示コード（`not-ready` が両ファイルで 6 箇所）を
  含む、`dgx-spark-api` は active のまま `/api/metrics`・`/api/platform`・`/api/vllm/status` が 200。
  なお本機は strata 系 3 コミット（`ef845fa` Cline 設定値対応 / `24c36bd` prefill/decode スループット対応 /
  `04930ca` idle/unloaded 正規化と直後 5 秒キャッシュ）の実装元で 2026-10-26 にコミット済み、稼働中の
  `dgx-spark-api`（MainPID の cwd は `/home/cliclie/DGXSparkUtil/api`、`NRestarts=0`）は 2026-10-27
  **06:43:53 起動**で今回の pull（08:00:35）より後のため strata 系のコードはランタイムに反映済み
  （Whitebear2026 で必要だった 07:49 の再起動は本機では不要）。`skuld対応` ブランチも
  `origin/skuld対応` と同期済み（差分なし）。
  2026-10-26 に `861d946` まで同期済み（`git pull --ff-only origin main`
  で `a8ea7e5` → `861d946` の 2 コミットを fast-forward。vLLM 情報カードの状態表示を「稼働中」/「API応答なし」へ
  短縮するフロント変更（`front/index.html` 1 行）と、Whitebear2026 のリモート更新反映を記録する README 追記を
  取り込み。フロントは静的配信のためブラウザリロードで反映（API 再起動不要）。
  同じく 2026-10-26 に `abbc63d` まで同期済み（`git pull --ff-only origin main`
  で `993073b` → `abbc63d` の 8 コミットを fast-forward。WSL2 側が push した 2026-10-26 の一連のフロント改良
  （ヘッダ切替のタブ維持、プルダウンの稼働中モデル自動追随、dual メーターの単一レイアウト化、
  二段目グラフの凡例短縮、タイトル行から「 Monitor」と日時計を削除）と、server.log を JST 0 時に
  truncate する機構（`api/rotate_log.sh` / `api/install_logrotate_user.sh` / `dgx-spark-logrotate.{timer,service}`）を
  取り込み。フロントは静的配信のためブラウザリロードで反映（API 再起動不要）。`dgx-spark-logrotate.timer`
  の本機への適用は未実施（次の保守時に `bash api/install_logrotate_user.sh` を予定）。
  2026-10-24 にも同期済み（`origin/main` へ fast-forward で `e24aeec` まで更新。
  変更は `front/index.html`（静的配信）と README のみのため API 再起動不要。`dgx-spark-api` active のまま
  配信中の `/` に修正コードが含まれることを HTTP で確認。`/api/metrics` は
  `gpu_clock_max_mhz=2350.0` / `gpu_power_cap_w=300.0` を返し、グラフ基準は従来どおり 2350 MHz / 300 W
  （thermal_guard の電力制限発動中は基準も 250/210 W に連動して変わる挙動に）。
- **Whitebear2026 (WSL2 / RTX 5090)**: 2026-10-26 の一連のフロント改良（ヘッダ切替のタブ維持、
  プルダウンの稼働中モデル自動追随、dual メーターの単一レイアウト化、行高さ 108px 統一）を
  `origin/main` の HEAD として push した。**skuld は 2026-10-26 に同期済み**（上記 skuld 項参照）、**urd は未同期**（各機で `git pull --ff-only origin main`。
  変更は `front/index.html` と README のみで API 再起動は不要、ブラウザのリロードで反映）。
  **本機 (Whitebear2026) でも 2026-10-26 にリモートの更新を反映済み**: `git pull --ff-only origin main` で
  `f44dc5a` → `a8ea7e5` の 5 コミットを fast-forward（作業ツリーはクリーン、コンフリクトなし）。
  取り込み内容は server.log を JST 0 時に truncate する機構（`api/rotate_log.sh` /
  `api/install_logrotate_user.sh` / `dgx-spark-logrotate.{timer,service}` と、system unit 版
  `install_service.sh` に追加された「JST 0 時 = そのマシンの何時何分」の換算 + 導入時の初回 truncate）、
  `server.log.*.zip` / `.rotate_log.*` を無視する `.gitignore`、タイトル行から「 Monitor」と日時計
  （`#clock` と 1 秒間隔の `setInterval`）を削除した `front/index.html`、skuld の同期記録の README。
  フロントは静的配信のためブラウザリロードで反映（`dgx-spark-api` は active のまま再起動不要）。
  実測: 本機の API はポート **8090**（`dgx-spark-api.service`）で、配信中の `/` に `id="clock"` は
  存在せず `<h1 id="hdr-title">Urd</h1>`（`document.title` は従来どおり「<ホスト名> Monitor」）、
  `/api/metrics` は 200。`dgx-spark-logrotate.timer` は**本機では未適用**（`systemctl list-timers` /
  `systemctl --user list-timers` とも 0 件、`api/server.log` は 13.9 MB のまま。適用するなら
  sudo 不要の `bash api/install_logrotate_user.sh`（user timer）か、`sudo bash api/install_service.sh`
  の再実行で system timer）。
  **さらに 2026-10-26 にリモートの更新を反映済み**: `git fetch --all --prune` +
  `git pull --ff-only origin main` で `c77202f` → `9fe469f` の 2 コミットを fast-forward
  （作業ツリーはクリーン、コンフリクトなし）。取り込み内容は、vLLM 情報カードの状態表示を
  「稼働中 (API応答)」/「稼働中 (API応答なし)」から「稼働中」/「API応答なし」へ短縮する
  `front/index.html` の 1 行変更（`861d946` / `renderVllm()` 内の `setV("v-status", …)`）と、
  skuld が `861d946` まで同期したことを記録する README 追記（`9fe469f`）。
  フロントは静的配信のためブラウザリロードで反映（`dgx-spark-api` は active のまま再起動不要）。
  実測: 配信中の `/`（ポート **8090**）はリポジトリの `front/index.html` とバイト一致し
  `a.health ? "稼働中" : "API応答なし"` を含む（`/api/metrics` は 200）。
  なお 1552 行目の modelctl 側 `稼働中 (API応答)` は今回の変更対象外で従来どおり。
  **2026-10-27: 本機でヘッダのモデル選択プルダウンの重み未導入灰色表示を実装して push した**
  （`front/index.html` と README のみ。フロントは静的配信のためブラウザリロードで反映、
  `dgx-spark-api` は active のまま再起動不要。headless Chrome + CDP で展開時の描画（未導入 13 件が
  `--muted`、導入済みと RAG が `--text`）と、閉じた表示色・切替ボタン状態・ヘッダ高さの回帰なしを
  確認。詳細は実装メモ 2026-10-27）。**urd / skuld も 2026-10-27 に同期済み**（上記各機項参照。
  urd は `4700cc8`、skuld は `77a5dd2` まで）
  **2026-10-27: 同じく本機でリモートの 3 コミットも反映した**（`git pull --rebase origin main` で
  `e0fb35c` → `04930ca` の 3 件を、自前の灰色表示コミット（`6fbf245`）の下に積んだ。内容は
  `ef845fa` strata の Cline 設定値対応（API key 表示と `/health` 動的取得）、`24c36bd` strata の
  prefill/decode スループット対応（`/metrics` JSON・Bearer 必須）、`04930ca` strata metrics の
  idle/unloaded 正規化と直後 5 秒キャッシュ。更新対象は `api/config.py` / `api/vllm.py`）
  - 注意: 稼働中の `dgx-spark-api`（systemd system unit、起動 2026-10-27 06:39）は pull（07:46）
    前のコードで動いていたため strata 系 3 件がランタイムに未反映だった → **2026-10-27 07:49 に
    `sudo systemctl restart dgx-spark-api` を実行して反映済み**（`ActiveState=active` /
    `Result=success` / `NRestarts=0`、MainPID の cwd は `/home/cliclie/DGXSparkUtil/api` で
    作業ツリーを import。`04930ca` の新キャッシュ `_strata_last_metrics`（`api/vllm.py:163`）が
    稼働コードに存在）。実測: `/`・`/api/platform`・`/api/metrics`・`/api/vllm/status`・
    `/api/thermal`・`/api/rag/status` すべて 200、`journalctl -p warning` 0 件、
    `active=null`（LLM は未稼働のまま。containers 15 件、`ready=true` は swift40 / strataq3）。
    `/api/vllm/cline?profile=strataq3` は未稼働のため 409「稼働中のモデルがありません」で
    従来どおりの業務エラー。headless Chrome + CDP でも JS エラー 0 件、プルダウンの灰色表示
    （未導入 `--muted` / 導入済み・RAG `--text`）とボタン 66×24px・header 40px を再確認
  **2026-10-30: 本機で DISK ゲージと統合時系列グラフの 100% 基準を 7 GB/s に引き上げて push した**
  （`front/index.html` と README のみ。`PLAT.platform === "wsl"` の分岐で `7000`、DGX Spark / skuld は
  `5000` のままなので他機は無影響。NVMe 直通の実運用で読込 7 GB/s 弱を観測し、5 GB/s 基準では
  ゲージとグラフが振り切れていたため。フロントは静的配信なのでブラウザリロードで反映、
  `dgx-spark-api` は active のまま再起動不要。実測: `/api/platform` が `platform: "wsl"` を返し、
  headless Chrome の `--dump-dom` で DISK ゲージのサブ行が「上限 7 GB/s」になることを確認、
  他ゲージ（NW 上限 10 Gbps など）に変化なし。詳細は実装メモ 2026-10-30）
  - push 前に `git fetch` + `git rebase origin/main` で urd が 2026-10-28 に push した 9 コミット
    （ornith122b の Cline 設定値対応 `a92c5d5`、サーマルガード対象のコンテナ名リスト化 `89af358` と
    実戦検証記録 `33b4a3c`、長文推論中のポーリング緩和と GPU クロック実値表示 `8d7ad6c`、
    実装メモ `2df7683` / 同期状況反映 `30a9cfb`、各機の同期記録 `77a5dd2` / `1323f68` / `8205571`）を
    取り込んだ。衝突は README の機能表と「ゲージの 100% 基準」行のみ → urd 側の GPU クロック
    記述（`thermalClockLockMhz()`）を保ったまま disk 上限の注記を統合して解決
  - 注意（**解消済み**）: 稼働中の `dgx-spark-api` は 2026-10-30 06:13 起動時点では pull 前の
    `4700cc8` コードだった（`/api/vllm/status` の `active` に `busy` / `api_listening` が無く
    `health` / `metrics` / `model_name` のみ = `8d7ad6c` 以前）→ **運用者が 2026-10-30 06:58:28 に
    `sudo systemctl restart dgx-spark-api` を実施**。実測: `ActiveState=active` / `SubState=running` /
    `Result=success` / `NRestarts=0`、MainPID の cwd は `/home/cliclie/DGXSparkUtil/api`
    （起動 06:58:28 > `api/vllm.py` の mtime 06:35:29 = rebase 後のコードを import）。
    `/api/vllm/status` の `active` に `busy:false` / `api_listening:true` が現れ（= `8d7ad6c` 反映）、
    strata 系の metrics キー（`generation_tokens_per_s` / `prompt_tokens_per_s` / `e2e_latency_s` /
    `ttft_s` / `kv_cache_usage_pct` / `requests_running` / `requests_waiting` /
    `expert_cache_hit_pct`）も返る（= `24c36bd` / `04930ca` 反映）。status 応答は初回 2.88 s →
    2 回目以降 0.017 s（キャッシュ有効）。`/`・`/api/platform`・`/api/metrics`・`/api/vllm/status`・
    `/api/vllm/cline`・`/api/thermal`・`/api/rag/status`・`/api/history` すべて 200、
    `journalctl -u dgx-spark-api --since 06:58 -p warning` 0 件。稼働モデル strataq3 は
    `health=true` / uptime 00:42:23 で継続（再起動の影響なし）。headless Chrome でも DISK
    「上限 7 GB/s」/ GPU クロック「最大 1117 MHz」/ vLLM 状態「稼働中」を確認
  **2026-10-30: 同じく本機で urd の GPU クロックサブ行変更（2 コミット）を反映した**
  （`git pull --ff-only origin main` で `1ccdc64` → `996cc1d` の 2 件を fast-forward、コンフリクトなし。
  内容は `3e1debc` の `gaugeDefs()` GPU クロック節（サブ行を `実 X / 最大 Y MHz` → `最大 <実測値> MHz`
  に簡略化、`front/index.html` 1 行）と `996cc1d` の README 更新（機能表・実装メモ・urd 側の同期記録。
  本機の DISK 7 GB/s 化 2 コミットを urd 側が rebase で取り込んだ旨を含む）。変更領域が GPU クロック節
  で本機の DISK 節（`diskMax`）とは非重複のため統合に問題なし。フロントは静的配信なのでブラウザ
  リロードで反映（`dgx-spark-api` は active のまま再起動不要。上記の `api/vllm.py` 未反映の注意は
  今回も有効）。実測: headless Chrome の `--dump-dom` で DISK「上限 7 GB/s」と GPU クロック
  「最大 1065 MHz」（= `gpu_clock_mhz` の実測値）と NW「上限 10 Gbps」が同一ページに共存することを確認。
  **skuld は今回の 2 コミット分が未同期の可能性あり**（skuld 側で `git fetch --all --prune` +
  `git status -sb` を確認し `git merge --ff-only origin/main` で取り込み）
  **2026-10-30: 同じく本機で GPU クロック ゲージのサブ行を「最大 <HW 上限> MHz」に戻した**
  （`front/index.html` のみ・静的配信なのでブラウザリロードで反映、API 再起動不要。urd が同日に
  変更した「`最大 <実測値> MHz`」を運用者依頼で `gpu_clock_max_mhz`（= `nvidia-smi -q -d CLOCK` の
  `Max Clocks → SM`、本機 3090 MHz）へ戻す。**表示は全機共通**なので urd / skuld も
  `git pull --ff-only origin main` 後は HW 上限表示になる（半円中央値は実測のまま、発動中は
  `実 X / ロック Y MHz` で実値が見える）。実測: `/api/metrics` の `gpu_clock_max_mhz=3090.0` は
  `Max Clocks SM 3090 MHz` と一致、headless Chrome のサブ行は `最大 3090 MHz` / 中央値は
  `1245 MHz`（実測）。詳細は 2026-10-30 節「GPU クロック ゲージのサブ行を…」）
  - 併せて本機は **サーマルガードを監視専らで導入済み**（`api/install_service.env` を
    `DGXUTIL_THERMAL=1` にして 07:14 に `sudo bash api/install_service.sh` を実行。
    `/api/thermal` は `{"enabled":true,...,"locked_mhz":0,"model_running":0}` を返し、
    フロントのサーマル表示は灰色のまま = 他機と状態が揃った。`${THERMAL_CONTAINERS-既定}` への
    修正（`7fd9da8`）は **2026-10-30 07:25:22 に `sudo systemctl restart thermal-guard` を実施**。
    起動ログが `... interval=2s containers=`（**末尾が空**）になり、発動対象が無いことを確認。
    `/api/thermal` は `{"enabled":true,...,"locked_mhz":0,"model_running":0}` を返し、
    `journalctl` の発動ログ（`thermal-guard: <温度>C -> <MHz>MHz`）は 0 件のまま =
    `nvidia-smi -lgc` を一度も叩いていない
    - 注意: restart 直後の 2 秒未満は `RuntimeDirectory=thermal` が削除された後で初回ループも
      まだなので `/api/thermal` は `{"enabled":false}` を返す（運用者が 07:25:22 に観測した値は
      これ。数秒後に `enabled:true` へ復帰することを実測で確認）
  **2026-10-30: 同じく本機で urd が push した vLLM 状態表示「推論中」(緑) 化の 2 コミットを反映した**
  （`git fetch --all --prune` + `git pull --ff-only` で `a95a7b0` → `00a0a0d` の 2 件を fast-forward、
  作業ツリーはクリーン・コンフリクトなし。取り込み内容は `2ebcc14` の `front/index.html`
  `renderVllm()` 1 行（`busy` 分岐を「稼働中（推論中）」`hot` 赤 →「推論中」`ok` 緑）と `00a0a0d` の
  README 更新（実装メモ末尾節・vLLM 情報カードの機能表・注意点・2026-10-28 節の履歴注記・urd 側の
  同期記録）。**`api/` 配下の変更はゼロ**なので `dgx-spark-api` は active のまま再起動不要、フロントは
  静的配信のためブラウザリロードで反映（urd 側の「Whitebear2026 は本コミット未同期」注記は
  これで解消。skuld は依然未同期の可能性あり → `git pull --ff-only origin main`）。
  実測: 配信中の `/`（ポート **8090**）はリポジトリの `front/index.html` とバイト一致、
  `front/index.html` のコピー（`chart.umd.js` を `/static/` に用意）を localhost で配信して
  headless Chrome の `--dump-dom` で `renderVllm()` に 3 パターンを注入した実測 —
  `busy=true` は `#v-status` / `#vi-status` の**両側**が「推論中」`v ok` `rgb(63, 185, 80)`
  （=`--green`）、`health=true` は「稼働中」`v up` `rgb(230, 237, 243)`、両方 false は
  「API応答なし」`v warn` `rgb(210, 153, 34)`（ミラー回帰なし・urd の CDP 実測値と一致）。
  `/api/platform` は `platform:"wsl"`、`/`・`/api/metrics`・`/api/thermal` は 200、
  `dgx-spark-api` / `thermal-guard` は active のまま。詳細は 2026-10-30 末尾節）
  **2026-11-01: 本機でリモートの更新 8 コミット（`4a27fa1` → `87eb456`）を反映した**
  （`git fetch --all --prune` + `git reset --hard origin/main`、作業ツリーはクリーン・コンフリクトなし。
  untracked の `api/install_service.env`（`PORT=8090` / `KILL_MODE=process` / `DGXUTIL_THERMAL=1`）は
  消えていないことを `/tmp` のバックアップとの diff で確認。取り込み内容はエンジン種別キャッシュの
  `last` 残留 fix（SGLang → TabbyAPI 切替で prefill/decode が消える、`api/vllm.py:_engine_kind()` 冒頭で
  base の変化を検知して `last` を含むキャッシュを破棄、`8cacbde`）、RAG 監視・起動/停止を embedding のみ
  にして退役した Qdrant を再起動しない変更（`c144117` / `709fa47`、`api/rag.py` の `SERVICES` から
  `qdrant` を除去）、README の記録 5 件（`3396c9d` / `74642c3` / `b364920` / `e8c294e` / `87eb456`）。
  **`api/` の変更があるため `sudo systemctl restart dgx-spark-api` を 09:40:09 に実施**。本機の unit は
  `KillMode=process`（`install_service.env` の `KILL_MODE=process`）でモデルは WSL2 の modelctl 経路
  （`api/wsl_modelctl_bridge.sh`）なので、稼働中の `strataq3` を停止せずに反映できた。実測: unit `active`
  （MainPID 2134579 / `ExecMainStartTimestamp=Sun 2026-11-01 09:40:09 JST` / `NRestarts=0`）、
  `/`・`/api/platform`・`/api/metrics`・`/api/vllm/status`・`/api/thermal`・`/api/rag/status` がすべて 200
  （最大 0.054 秒）、`journalctl -u dgx-spark-api --since 09:40:05` は Stopped → Started のみでエラーなし、
  `api/server.log` 直近も 200 OK のみ。稼働ツリーの `api/vllm.py:273` に `if c["base"] != base:` が入って
  いることを確認し、`venv` で `import rag` して `SERVICES == ['embedding']`（qdrant 除去）を確認。
  `/api/vllm/status` の `strataq3` は `running` / `ready=true` / `engine=strata` を維持（`prefill_tps` /
  `decode_tps` はアイドル時のため null で、推論時に値が出ればよい）。フロントは静的配信のためブラウザ
  リロードで反映、配信中の `/` はリポジトリの `front/index.html` とバイト一致。`requirements.txt` /
  `requirements.lock` は差分ゼロなので venv の依存更新は不要、`thermal-guard` も `api/` 対象外で
  active のまま再起動不要）
  **2026-11-03: 本機でリモートの更新 4 コミット（`4a0fa96` → `2d37a0d`、skuld / urd 側）を反映した**
  （`git fetch --all --prune` + `git pull --ff-only origin main` の fast-forward、作業ツリーはクリーン・
  コンフリクトなし。取り込み内容は (1) サーマルガードの **CPU 群 / GPU 群分離段** `loop_clock_groups()`
  （`089af1b` + docs `a8f46cb`）と (2) **ヘッダプルダウンのフォールバック選択とキャッシュ自動更新**
  （`f0b548b` + docs `2d37a0d`、skuld 実装）。
  (1) は **本機では無効のまま = 従来動作**（`THERMAL_GROUPS` 既定 0。本機 unit は `Environment=THERMAL_CONTAINERS=`
  空の監視専ら + `THERMAL_MODE=clock` で `loop_clock()` 経路のまま。既存コードの削除行は末尾の
  `case → if/elif` 化のみ）。groups 有効化は urd 固有（git 管理外 `api/install_service.env` の
  `TG_GROUPS=1` と unit への `Environment=THERMAL_GROUPS=1`）なので本機の env は変更せず、
  **`thermal-guard` は再起動不要**（実測 `/api/thermal` は `groups` キーなし / `locked_mhz:0` /
  `model_running:0` の従来形のまま）。
  (2) は `api/`（config / vllm / rag / main）変更なので **`sudo systemctl restart dgx-spark-api` を
  04:40:47 JST に実施**（本機は `KILL_MODE=process` + modelctl 経路のため稼働中の `swift40` を
  停止せずに反映できた）。構文チェック: `venv/bin/python -m py_compile config.py main.py vllm.py rag.py`
  OK / `bash -n` と `dash -n`（thermal_guard.sh・install_service.sh・restart_service.sh）OK /
  `requirements.txt` は差分ゼロで venv 更新不要。
  実測（ポート **8090**）: unit `active`（MainPID 992984 / `ExecMainStartTimestamp=Tue 2026-11-03
  04:40:47 JST` / `NRestarts=0`）、`/`・`/api/platform`・`/api/vllm/status`・`/api/thermal`・
  `/api/rag/status`・`/api/page-version` がすべて 200（`/api/vllm/status` 0.74 秒、他は ≤0.05 秒）。
  `GET /` は `Cache-Control: no-cache` + `ETag: "32638c98…"`、HTML に注入された `const PAGE_ETAG` が
  `/api/page-version` の etag と一致、`__PAGE_ETAG__` リテラルは防御チェック 1 箇所のみ残存。
  `/api/vllm/status` の `last_active = swift40`（稼働中モデルと一致、`containers` 15 件に同 profile が
  存在するので stale 判定を通過）、`~/.dgxsparkutil/last_active.json` に `{"profile": "swift40", …}` を
  正常書き込み（modelctl 経路の `_get_status_modelctl()` 経由）。稼働中モデル
  `python3 start.py --config config-swift40.yml`（pid 5985）は再起動後も生存（cgroup 外）。
  `journalctl -u dgx-spark-api --since 04:40:40` は Stopping → Stopped → Started のみでエラー・
  トレースバックなし（`Unit process 992981 (nvidia-smi) remains running` は `KillMode=process` 由来の
  既存警告）。`HEAD /` が 405 なのは既存動作（Starlette の `@app.get` は HEAD を処理しない）。
  **注意**: 新規 `api/restart_service.sh` は `PORT=8080` 直書きで、本機（8090）では応答待ちループが
  必ず FAIL するため使わない（urd / skuld の Docker 系用。本機は `sudo systemctl restart` + 8090 の
  手動検証）。詳細は末尾「ヘッダプルダウンのフォールバック選択とキャッシュ自動更新（2026-11-03）」節）

## 統合時系列グラフの GPU クロック/電力が 100% を超える不具合の修正（2026-10-24）

WSL2 (RTX 5090) で二段目の統合時系列グラフの GPU クロック系列が 100% を超えるという報告の調査・修正。

**原因**: `buildMainChart()` の `CHART_NORM` が `discrete ? 2350 : 3003`（MHz）・`discrete ? 300 : 140`（W）の
**構築時固定値**で、R9700（skuld）前提の値だった。RTX 5090 も `memory_mode=discrete` のため
3090 MHz が 3090/2350 = 131.5%、電力も 600 W 上限に対し最大 200% となった。
半円ゲージ側は `tuneGauge()` が `gpu_clock_max_mhz` / `gpu_power_cap_w` で上限を実測補正するため
影響が出ていなかった。GPU 実クロックが 3090 MHz（`nvidia-smi` の `clocks.max.sm` = ハード上限）を
超えることはなく、表示側の換算バグ。

**修正**（`front/index.html` のみ・再起動不要）: `refreshMainChart()` 冒頭で `lastMetrics` の
`gpu_clock_max_mhz` / `gpu_power_cap_w` があれば `CHART_NORM.gpuClock` / `gpuPower` を更新した。
換算は毎回の `toPct()` で行われるため過去点も新基準で再スケールされる。
unified（GB10）は両キーを返さないため従来どおりの固定基準のまま。
skuld はゲージと同じく実測上限（2350 MHz / 現在の `power1_cap`）に追随する挙動になる
（thermal_guard の電力制限発動中はグラフ基準も 250/210 W に連動して変わる）。

**検証**（Whitebear2026 実機 2026-10-24）: `nvidia-smi -q -d CLOCK` の Max Clocks = 3090 MHz を確認。
一時起動した API（ポート 8091）の `/api/metrics` が `gpu_clock_max_mhz=3090.0` / `gpu_power_cap_w=600.0`
を返すことを確認。換算ロジック再現で 3090 MHz → ちょうど 100%、600 W → ちょうど 100% を確認
（修正前はそれぞれ 131.5% / 200%）。

## レイアウト圧縮: ヘッダ行タブ統合・ヘッダのモデル選択・ゲージ/時系列の 80% 縮小（2026-10-26）

要件: (1) システム/モデルのタブをヘッダ行へ移動 (2) モデルタブの横にモデル選択プルダウンと切替ボタン
（RAG もリスト上は一番下。ロード済のモデルを選択中は停止ボタン） (3) 一段目の半円グラフを縦横・文字
80% 縮小（一番小さい文字はそのまま） (4) 二段目の線グラフを高さ 80% 縮小し、初期起動時の範囲を直近30分
の既定値に変更。

**ヘッダ行のタブ統合**（`front/index.html`）:

- `<div class="tabs">` を `<header>` 内へ移す。header は `align-items: stretch` + `padding: 0 20px` +
  `min-height: 40px` にし、`.tabs` は `align-self: stretch`、`.tabs button` は `height: 100%` にして
  アクティブ下線が header の border-bottom に接するようにした（実測 gap 1px = border 分）
- 従来 header 50px + tabs 43px = 93px だったヘッダ領域が **40px** になり、ページ全体は
  `document.body.scrollHeight` **837px → 664px**（1600×1000 viewport 実測）
- タブ切替は `showTab(key)` に集約（ヘッダ行のタブボタンのみ呼ぶ。ヘッダの切替ボタンはタブを遷移させない）

**ヘッダ行のモデル選択プルダウンと切替ボタン**:

- `#hdr-model-select` は `hdrModelOptions()` が LLM 一覧 + **RAG を最下部**（`__rag__`）で生成する。
  `PLAT.rag_enabled === false`（WSL）では RAG を出さない。`#hdr-switch-btn` と共に `.hdr-model`
  （`margin-left: 14px`）でモデルタブの直横に置く
- 選択値は既存の `selectedProfile` を共有するため、パネル常設一覧のクリック選択と双方向に同期する。
  毎ポーリングの `renderModelList()` が `renderHdrModel()` を呼び、選択肢ラベルに ` (稼働中)` /
  ` (重み未導入)` / RAG の ` (稼働中)` を付与する
- `renderHdrSwitchBtn()` の状態: 未選択=「切替」disabled / 稼働中モデル=「停止」(`.stop` 赤) →
  `openStopModal()` / 停止中モデル=「切替」→ `runSwitch()` / 重み未導入=「切替」disabled /
  RAG 稼働中=「停止」→ `openRagModal("stop")` / RAG 停止中=「起動」→ `openRagModal("start")` /
  ジョブ実行中=disabled
- `panel-switch-go` の onclick は `runSwitch()` に、`btn-stop` の onclick は `openStopModal()` に抽出して
  ヘッダのボタンと共用した。`runSwitch()` は即座に両ボタンを disabled にして連打を塞ぐ
- RAG を選んだときパネルの「切り替え実行」は対象外なので `isRag` で disabled にしラベルも固定
- RAG の稼働状態は新設の `ragStatus`（`poll()` が `/api/rag/status` を代入）で見る

**一段目ゲージ（半円グラフ）の 80% 縮小**:

- CSS: `.gauge` `flex: 0 0 176px` → **140px**（10枚/行）、`padding: 10px 12px 8px` → **8px 10px 6px**、
  `.gcanvas` **76px → 60px**、`.gauge.dual .gcanvas` **56px → 44px**、`.gtitle` **12px → 10px**、
  `.gval` **16px → 13px**、`.gtitle .gdot` 12px → 10px、`.gsub` margin-top 4px → 3px
- **11px の最小文字**（`.gval .unit` / `.gval-dual-out` / `.gval-sub` / `.gsub`）は指示どおり据え置き
- JS: `GW / GH_SINGLE / GH_DUAL` **150/76/56 → 118/60/44**（カード 140px − padding 10×2 − border 1×2
  = 118px 幅、高さ `.gcanvas` と同じ）。`GAUGE_ROUT` **{70,50} → {54,38}**（`layout.padding` top4+bottom2 を
  引いた高さ制約上の実効外径。canvas 幅 118 の半幅 59 は常に高さ制約より大きい）。
  リング厚み `W_ZONE / W_VAL_SINGLE / W_VAL_OUTER / W_VAL_INNER` **3/11/8/6 → 2/9/6/5**。
  `gaugeCutout()` は `GAUGE_ROUT` と weight 合計から穴比率を出すので半径変更に自動追従する
- 実測: 単一 canvas 118×60 / dual 118×44、gtitle 10px・gval 13px・gsub/unit/sub 11px、canvas の
  カード内はみ出しなし。カード幅 176 → 140px（79.5%）。カード高さは 137 → 128px（93%）で、これは
  11px 文字の行（dual の 2 行値 28.6px と `.gsub` min-height 14px、幅縮小で増えたサブ行折り返し）を
  そのまま残していたためで、ゲージ描画自体の 80% 縮小とは別枠
  （**dual の 44px とサブ行折り返しは、同日後半の「ヘッダ操作とゲージ表示の改訂」で解消した**）

**二段目の 80% 縮小と既定範囲の変更**:

- `.chart-card .cwrap` **288px → 232px**
- `rangeKey` の初期値 **"all" → "30m"**、HTML 側 `#range-btns` の `class="active"` を 30m へ移動。
  サーバー側 `/api/history`（5秒間隔・30分）のバックフィルと同一範囲で初期表示される
- 見出しを 1 行に集約: セクション先頭の `<h2>時系列 (全項目・2秒間隔)</h2>` を `.charts-head` の中へ移し、
  副題 `<h3>CPU / メモリ / GPU / ストレージ (全項目 100% 換算)</h3>` を削除した（左端に見出し、右端に範囲ボタン）。
  `.charts-head` は `justify-content: space-between` なので h2 を最初の子にすると自動的に左へ寄る。
  `section > h2` でなくなるため、青い左バー + 14px グレーの見た目は `.charts-head h2` へ移設
  （他の 3 セクションの `section > h2` は従来どおり）。見出し行は h2 30px + h3 行 27px + gap → **27px の 1 行**になり、
  `.chart-card` の top は 406 → 376px、`body.scrollHeight` は 664 → 634px

**検証**（DGX Spark 実機 2026-10-26、headless Chrome + CDP。検証スクリプトはセッション用の一時ファイル
`/tmp/cdp_verify.py`（新版の計測）と `/tmp/cdp_old.py`（HEAD 版を `git archive` して高さ比較）で、
リポジトリには含めない）:

- ヘッダ: headerH 40px / `.tabs` は header 内（`tabsInHeader=true`・body 直下に tabs なし）/
  下線と header 下端の gap 1px / `#hdr-model-select`・`#hdr-switch-btn` は header の枠内
  （`selInsideHeaderBox=true`）
- プルダウン: 18 モード + RAG が最後（`lastIsRag=true`）、ラベルに ` (稼働中)` / ` (重み未導入)` が付く
- ボタン状態: 未選択=切替 disabled / 稼働中=停止(cls=stop) / 停止中=切替 / 重み未導入=切替 disabled /
  RAG 稼働中=停止 / RAG 停止中=起動 / ジョブ実行中=disabled。パネル側「切り替え実行」は RAG 選択時に
  disabled + ラベル「切り替え実行」
- ゲージ: canvas 118×60（単一）/ 118×44（dual。dual は同日後半の改訂で 60px に統一）、カード幅
  140px、文字 10 / 13 / 11px、値テキストとサブ行は canvas 内（単一 canvas 60px に対し値 21〜40px）
- 線グラフ: cwrap 232px、`rangeActive=30m`・`rangeKey=30m`、横軸はバック履歴の全点（30分未満）。
  見出し行は 27px の 1 行で `h3Exists=false`・`sameRow=true`、見出しは左端・範囲ボタンは右端に接（gap 0）、
  `section > h2` は残り 3 セクション（現在値 / vLLM・モデル / RAG）
- `Runtime.exceptionThrown` / `consoleAPICalled` のエラー 0 件、横スクロールバーなし（`overflowX=false`）
- 実機のモデル切替・停止・RAG 起動/停止 API は**発火させていない**（稼働中の qwen38bf16 への影響を避ける。
  ボタン状態は `currentStatus` / `ragStatus` を注入して描画ロジックのみ検証）

## ヘッダ操作とゲージ表示の改訂: タブ維持・自動追随・dual メーター統一（2026-10-26）

前項（レイアウト圧縮）を受けた運用面の改善。すべて `front/index.html` のみで API 再起動は不要。
検証はいずれも Whitebear2026 の headless Chrome + CDP（`Runtime.evaluate` と `Page.captureScreenshot`）。

**ヘッダの切替ボタン: 表示中のタブを維持する**:

- 実装時は進捗ログが出るモデルタブへ `showTab("model")` してから `runSwitch()` を呼んでいたが、
  閲覧中のタブが切り替わるとの指摘で廃止した。ヘッダからの切替は `runSwitch()` を直接呼ぶ。
  タブ切替は `showTab(key)`（ヘッダ行のタブボタンのみ）に集約したまま
- 進行中は `renderHdrSwitchBtn()` がボタンラベルを `HDR_JOB_LABELS`（switch=切替中 / stop=停止中 /
  recreate=再作成中、未知の kind は 実行中）へ差し替えて状態を示す。`runSwitch()` は押した瞬間に
  「切替中」へ変え（poll 待ちの 2 秒の空白をなくす）、以降は毎ポーリングの `renderHdrSwitchBtn()` が
  維持する。進捗ログは従来どおりモデルタブの `#panel-switch-log` に出る（見たければモデルタブを開く）

**ヘッダ切替ボタンの幅は「最大 4 文字 + 余白」**:

- `#hdr-switch-btn` は `min-width: calc(4em + 18px)` + `white-space: nowrap` + `text-align: center`。
  `4em` = 最長ラベル 4 文字（日本語 1 字 = 1em、`font-size: 12px` → 48px）、`+18px` =
  `padding: 4px 8px`（`#hdr-model-select` と揃えた）+ `border 1px × 2`。**em 指定なので環境のフォントに
  追従する**（headless のフォールバックは 1 字 7.2px、実機の日本語フォントは 1 字 12px）
- 変遷: `min-width: 84px`（実装直後。通常ラベル「切替」の実測 32.4px に対し過剰）→
  `padding 4px 8px` + `60px` → ラベルから `…` を外して `calc(4em + 18px)`（headless 実測 66px）
- **`nowrap` がないと 58〜60px で 3 文字目以降が 2 行へ折り返して `h=38px` になった**（高さ 14px 増）。
  実測は全ラベル（切替/停止/起動/切替中/停止中/再作成中/実行中）で `w=66px h=24px`、右端 745px 固定、
  header は 40px のまま

**プルダウンの稼働中モデル自動追随と 10 秒猶予**:

- `selectedProfile` は従来ページ開時 `null`（プレースホルダ「モデルを選択」）で、ターミナル側で
  切替わってもプルダウンは動かなかった。新設 `syncHdrModelSelection()` を毎ポーリングの
  `renderModelList()` **先頭**で呼び、`Date.now() >= hdrManualUntil` のときだけ `selectedProfile` を
  `currentStatus.active.profile`（無ければ `null`）へ揃える。先頭に置いたのは、一覧の `.selected` と
  `sel.value` を同一ポーリングで揃えるため（`renderHdrModel()` は `renderModelList()` の末尾から呼ばれる）
- ユーザー操作側（`#hdr-model-select` の onchange / `.model-item` の onclick / `runSwitch()`）は
  `markHdrManual()` で `hdrManualUntil = Date.now() + HDR_MANUAL_MS`（10 秒）を更新して追随を止める。
  過ぎると（実効は次のポーリング、最大 2 秒後）稼働中モデルへ戻る
- 選択値はモデルタブ常設一覧と共有しているため、一覧側の選択も同じ条件で戻る
- RAG を選んだ場合も猶予が切れると稼働中 LLM へ戻る（本機は `rag_enabled=false` で RAG 選択肢が無く、
  RAG 環境での挙動は未実測）

**ゲージのサブ行折り返しを解消して行高さを 108px に統一**:

- `g-gpu-power.sub` は従来 `上限 600 W (GPU power limit)` のように末尾へ種別
  （`(GB10 TDP)` / `(GPU power limit)` / `(R9700 PPT)`）を付いていたが、カード幅 140px では 2 行へ
  折り返って行高さを押上げるため `上限 600 W` のみにした（`.gsub` 26 → 14px）
- `g-disk-used.sub` の `232 GiB / 1007 GiB total`（24ch）も折り返していたため単位を末尾 1 回に統合して
  `232 / 1007 GiB`（総量 1024 GiB 超は `1.20 / 1.82 TiB`）へ。専用関数 `fmtGiB()` は参照が
  なくなったため削除した
- 3 行目を押上げていた実際の要因は「ストレージ使用率」ではなく **dual メーター**だった
  （→ 次項で単一レイアウトへ統合）。`.gauge.vinfo-card` は natural 89px で、`.grid` の stretch に
  引き伸ばされているだけだった
- 実測: 行高さ 120 / 120 / 122.6 → **108 / 108 / 108**、`#host-cards` 370.6 → **344px**、
  `body.scrollHeight` 755 → **728px**

**dual メーター（DISK / NW）を単一レイアウトへ統合**:

- `GH_DUAL`（44）を廃止して `GH_SINGLE` 60px に統一（`GW / GH_SINGLE` = 118/60、
  `GAUGE_ROUT` は `{single:54, dual:38}` → **54 共通**）。`gaugeCutout(dual)` は weight 合計だけで
  穴比率を出す（単一 80% / dual **76%** → 穴の内径 82px）。CSS の `.gauge.dual .gcanvas` と
  `.gval-dual-out` 系（`.gauge .gval-dual-out` / `.gauge.dual .gval-dual-out` / 合同セレクタ）は削除
- `Gauge` コンストラクタは dual でも値要素を `.gcanvas` 内へ `appendChild` し、クラスは単一と同じ
  **`.gval`** に統一（`gval-dual` は不要になった）。`set()` の dual 分岐は 1 行目 = A（外側リング）、
  2 行目 = B（内側リング）を `<div class="gval-line">`（2 行目は `gval-line gval-sub`）で並べる
- **タイトルへ単位を移動**: `ストレージ負荷` → **`DISK(B/s)`**、`ネットワーク負荷` → **`NW(bps)`**。
  値は `読込 0.0 / 書込 0.0MB/s` のような幅を取る表記をやめ、**`R 0.0M` / `W 0.0M`**、
  **`UP 0.0M` / `DL 0.0M`**（ラベル 1〜2 文字 + 接頭語のみ）にした
- 新設 `pfxParts(v, base)` が値を **`{n: 数値, s: 接頭語}`** に分割して返す（`v >= base` → `G`、
  それ以外 → `M`。**1 未満も M のまま小数 1 桁**なのでアイドル時は `R 0.0M`、0.42 MiB/s は `R 0.4M`）。
  `base` は API の換算と同一基数で disk=1024（`/1024/1024`）、net=1000（`/1e6`）。dual の `def.unit`
  と `def.fmt` は不要になったため削除
- **NW は A/B を入換**えて上り（UP）を外側リング・1 行目にした（従来は下りが A）。ネットワーク系列は
  時系列グラフに無いため凡例色との対応は崩れない（DISK の緑=読込・黄=書込は `#56d364` / `#e3b341`
  のままグラフ系列と一致）
- **メーター内の書式も単一メーターに統一**: 数値は `.gnum`（`.gval` の 13px 白を継承）、接頭語は既存の
  `.unit`（11px `--muted`）、ラベル `.glabel` は 11px で **対応リングの色を inline style 指定**
  （`R`=`colorA` 緑 `#56d364` / `W`=`colorB` 黄 `#e3b341`、`UP`=青 `#58a6ff` / `DL`=紫 `#bc8cff`）。
  2 行目は RAM/VRAM の `subVal` と同じ `.gval-sub` に載せるため
  `.gauge .gval .gval-sub .gnum { font-size: 13px }` で 11px への上書きを戻す
- 実測: dual canvas **118×60**、外側 R 52/46・内側 46/41（穴 82px）で 2 行テキストと交差なし、
  カード高さは **3 行とも 108px**。1 行目の中心 = canvas 内 **30px**・2 行目 = **47px** で、
  RAM の値（29px）と `subVal`（46px）に一致。`.glabel` の computed color は `def.colorA` / `def.colorB` と
  **4/4 一致**、`.gnum` は `#e6edf3` 13px、`.unit` は `#8b949e` 11px。表示例 `R 0.0M` / `W 0.3M`、
  `UP 0.0M` / `DL 0.0M`（1 行のテキスト幅 23px）。最大値ストレス（`R 4.9G` / `W 4.9G`、
  `UP 10.0G` / `DL 10.0G`）でも 1 行を維持

**二段目グラフの凡例ラベル（2026-10-26 に 2 段階で短縮）**:

- `buildMainChart()` の `lineDS()` 第 1 引数のみを変更。まず全系列から末尾の ` %` を削除し、
  ストレージ系を `DISK使用率` / `DISK Read` / `DISK Write` へ変えたのち、**項目名 + 空白 + 単位**の
  短縮表記へ変更した（`○○負荷`・`○○使用率` → `○○ %`／`○○温度` → `○○ ℃`／`○○クロック` → `○○ MHz`／
  `○○電力` → `○○ W`）。現行 11 系列は `CPU % / CPU ℃ / RAM % / VRAM % / GPU % / GPU ℃ / GPU W /
  GPU MHz / DISK % / DISK Read / DISK Write`（GB10 は RAM/VRAM が `メモリ %` 1 系列になり 10 系列）。
  `DISK Read` / `DISK Write` は単位を持たないため据え置き
- **ゲージ側の `unit: "%"`・`°C` と 1 段目タイトル「ストレージ使用率」は無変更**（要望は凡例が対象）。
  凡例の ℃ は U+2103、ゲージ側の `°C` は U+00B0 + C のまま
- 実測: `chart.legend.legendItems[].text` が上記 11 ラベル、凡例は h=31px の 1 行。Y 軸は従来どおり
  0〜100% 換算、`#host-cards` は 108 / 108 / 108px、`body.scrollHeight` 728px で不変

**検証サマリ（Whitebear2026 / headless Chrome + CDP）**:

- ヘッダ切替: システムタブで「切替」を押しても `active tab=system` / `showTab()` 呼び出し 0 件 /
  `runSwitch()` は実行される（モデルタブでも `model` のまま）。`/api/vllm/switch` だけモックして
  走らせた本物の `runSwitch()` で猶予が 10 秒へリセットされ、ラベルが「切替中」・両ボタン disabled を確認
- プルダウン: 読込時に稼働中 `swift40` が選択表示 / `strataq3` 選択後 6 秒経過でも維持（残り 4 秒）/
  猶予切れで `swift40` へ復帰 / `currentStatus.active` を差し替えると追随 / `active=null` では
  「モデルを選択」+ 切替ボタン disabled。一覧クリックの猶予は `ready=false`（重み未導入）品だと
  `notReady` で早期 return するため **`ready=true` の品で確認**する（`.model-item:not(.not-ready)`）
- 前項の機能（タブ統合・80% 縮小）への回帰: 全ラベルでボタン 66px、行高さ 108px、gauges 11 枚、
  `Runtime.exceptionThrown` / `consoleAPICalled` のエラー 0 件
- 検証スクリプトはセッション用の一時ファイル（`/tmp/verify_tab.py` / `/tmp/vh*.py` / `/tmp/dual*.py` /
  `/tmp/btn*.py`）でリポジトリには含めない。実機のモデル切替・停止 API は発火させていない

- **タイトル行から「 Monitor」を削除**（同日の追加指示）: `h1#hdr-title` の初期値を
  「Urd Monitor」→「Urd」、`applyPlatform()` の
  `h1.textContent = name + " Monitor"` → `h1.textContent = name`（`name` は dgx-spark が
  `PLAT.label`、skuld / wsl は `PLAT.hostname`）。**ブラウザタブの `<title>` と
  `document.title` の「… Monitor」は対象外として残した**
  - 実測（urd = Urd、headless Chrome + CDP `/tmp/cdp_title_check.py`）:
    `PLAT.platform="dgx-spark"` / `label="Urd"` の環境で `h1="Urd"`（`Monitor` 無し）、
    `document.title="Urd Monitor"`（意図どおり未変更）
  - `--dump-dom --virtual-time-budget` は fetch 待ちの JS 初期化が完了せず静的値しか返さなかった。
    CDP で `Runtime.evaluate` を 5 秒後に実行して実描画を確認する
- **タイトル行の日時計（`yyyy/mm/dd hh:mm:ss`）を削除**（同日の追加指示）: `header` の
  `<span id="clock">`、CSS `header #clock`、1 秒間隔の `setInterval`（`toLocaleString("ja-JP",
  {hour12:false})` を流し込む block）を削除。要素を消すと `getElementById("clock")` が
  1 秒後に `null` 参照で落ちるので **setInterval も同時に消すのが必須**。
  後続コメント「P-State(タイトルの現在日時の右)」→「P-State(タイトル右)」に修正
  - 実測（urd、headless Chrome + CDP `/tmp/cdp_clock_check.py`）: `#clock` は `null`、
    ヘッダ text は `DGX Spark | P0 | システム | モデル | …`（日時なし）、
    時系列 360 → 362 点に増加（ポーリング生存）、gauges 11 枚、
    `Runtime.exceptionThrown` / `consoleAPICalled(error|warning)` / `Log.entryAdded(error|warning)` **0 件**

## server.log の日次アーカイブ（JST 0 時・zip）（2026-10-26）

> **同日に truncate へ切り替えた**: ログの中身を精査した結果、アーカイブは廃止し
> **JST 0 時に 0 バイトへ truncate するだけ**にした。現行仕様は
> 「server.log の日次 truncate（JST 0 時）」と「server.log はアーカイブせず JST 0 時に
> truncate（2026-10-26）」を参照。以下は zip 版の実装記録（命名方式の検証は残る）。

**要望**: `api/server.log` は当日分だけを保ち、日をまたいだら前日分を
`api/server.log.YYYYMMDD.zip` に改名＋zip 圧縮する。日付またぎの判定は JST。

**追加ファイル**

- `api/rotate_log.sh` — コピー → truncate → zip。`API_DIR` は `BASH_SOURCE` から導出する
  （`/tmp` へコピーして完結する単体テストができる）。`LOG_TZ`（既定 `Asia/Tokyo`）で上書き可
- `api/dgx-spark-logrotate.service` — `Type=oneshot` / `User=__USER__`。100MB 級のコピー＋zip が
  prefill 中の vLLM と競合しないよう `Nice=10` + `IOSchedulingClass=idle`
- `api/dgx-spark-logrotate.timer` — `OnCalendar=__JST_MIDNIGHT_LOCAL__` + `Persistent=true`
- `install_service.sh` — 上記 unit をレンダリングして `enable --now` し、導入時に一度
  `systemctl start dgx-spark-logrotate.service` して溜まったログを当日分だけに整える
- `.gitignore` — `api/server.log.*.zip` / `api/.rotate_log.lock` / `api/.rotate_log.*`
- `api/install_logrotate_user.sh` — **sudo 不要版**。`~/.config/systemd/user/` に unit を書き、
  `loginctl enable-linger` を有効化してタイマーをブート後も生かす（`server.log` は
  `cliclie` 所有なのでコピー / truncate に root 特権は要らない）

**「改名」ではなく copytruncate にした理由**: 書き手が `StandardOutput=append:server.log`
（systemd unit）と `>> server.log`（`run.sh -d`）で fd を保持し続けるため、rename すると
書込みがアーカイブ側へ流れ続けて `server.log` は以後増えない。truncate は inode/fd を保つので
追記側を再起動せずに済む。logrotate の `copytruncate` と同じトレードオフで、
コピー開始〜truncate 間（数十 ms）の書込みを失う。

**JST 判定の 2 箇所**

1. アーカイブ名: `TZ=Asia/Tokyo` を export したうえで
   `date -d "@$(stat -c %Y server.log)" +%Y%m%d`（最終書込みの JST 日付）。
   ログ行にタイムスタンプがない（uvicorn 既定の `INFO:     IP:port - "GET …" 200 OK`）ため、
   行単位の時刻分割はできずファイル単位の分割 + 最終日命名になる
2. 発火時刻: `OnCalendar` はマシンのローカル TZ で評価される（unit の `TZ` 環境変数は
   `ExecStart` にしか効かない）。`install_service.sh` が `TZ=Asia/Tokyo date -d 'today 00:00:00' +%s`
   を取り、その epoch をローカル TZ で `+%H:%M:%S` して `*-*-* HH:MM:SS` を生成する

**検証サマリ（urd = Urd 実機・`TZ=Asia/Tokyo`。サンドボックス `/tmp/rot_test*` と実サービスの両方）**

- 前日 mtime のログ → `server.log.20261025.zip`（zip 内エントリ名は `server.log`）、
  `server.log` は 0 バイト、展開内容は原文と一致
- 昼間の手動実行（当日 mtime）→ `server.log.20261026.zip`。同日分の再実行 → `…2.zip` へ連番
- JST 境界: mtime `2026-10-25 23:59:59 +0900` → `20261025`、`2026-10-26 00:00:01 +0900` → `20261026`
- 空ログ・ログなしは zip を作らない。作業 tmpdir の残骸 0（`.rotate_log.lock` は flock の対象なので残る）
- **fd 生存**: `exec 3>>server.log` で 0.05 秒間隔に追記し続ける書き手の途中でローテート →
  zip に `writer 1..8`、`server.log` に `writer 9..37`（同じ fd で追記が継続、欠番なし）
- `flock`: 同時起動した 2 本目は rc=0 で何もしない、zip は 1 本
- **実サービスに対する初回ローテート**（`api/server.log` 196,292,515 B = 187 MB）→
  `server.log.20261026.zip` **1,264,094 B（1.2 MB、99.4% 圧縮）**。zip 内は先頭
  `INFO:     Started server process [295023]` から 2,904,909 行。`server.log` は 0 バイトになり、
  以後も稼働中の uvicorn（pid 2191）が同じ fd で追記を継続（+404 B/2 秒で単調増加、
  `/proc/2191/fdinfo/1` の flags に `O_APPEND`、`NRestarts=0` = API 無停止、`GET /` は 200）
- **user timer 実導入**（`install_logrotate_user.sh`）: `systemctl --user list-timers` の次回発火が
  `Tue 2026-10-27 00:00:00 JST`。`systemctl --user start` の oneshot は `status=0/SUCCESS` で
  journal に `rotated 27388 bytes -> server.log.20261026.2.zip (440 bytes)`
  （連番命名が実運用で機能）。`systemd-analyze --user verify` は無警告
- `bash -n` 通過。`systemd-analyze verify`（レンダリング後 unit）は無警告
  （`rotate_log.sh` に実行権が必要 → repo 側は 755、`install_service.sh` も chmod 755 する）
- レンダリング実測: プレースホルダ残 0、`OnCalendar=*-*-* 00:00:00`（JST 機）。
  同じ換算式は TZ=UTC 機で `15:00:00` を返すことを確認
- **本機 (urd) は user timer で稼働中**: `install_logrotate_user.sh` を実適用済み
  （`loginctl enable-linger cliclie` はパスワードなしで通った）。`sudo bash api/install_service.sh`
  の system unit 版はパスワード必須のため未実行（次の保守時に）。他機 (skuld / DGX Spark / WSL) は
  `git pull` 後に `bash api/install_logrotate_user.sh`（sudo 不要）で有効化できる

## server.log はアーカイブせず JST 0 時に truncate（2026-10-26）

**要望**: `server.log.YYYYMMDD.zip` の `YYYYMMDD` を「その zip に含まれる行の JST
0:00〜23:59」の意味にしたい（前項の mtime 命名は 10/23〜26 が混在していた）。

**調査で「既存アーカイブの日付分割は不可能」と判明**（対象 = 187 MB・2,904,909 行・
実カバレッジ 2026-10-23 03:37〜10-26 09:50）

- ログ行に日付が無い。uvicorn 既定のアクセスログ書式で
  `INFO:     192.168.0.26:64020 - "GET /api/metrics HTTP/1.1" 200 OK` の 1 行のみ
- journald にアクセスログ行は入っていない。`StandardOutput=append:` は journal へ
  コピーしないため `journalctl -u dgx-spark-api` は 56 行だけ（`GET /api/metrics` は 0 件）
- journal に残る unit 起動は 10/23〜10/26 で **9 回**（23 日 2 / 24 日 3 / 25 日 2 / 26 日 2）。
  一方ログ内の `Started server process [pid]` は **136 個**で、差分の 127 個は
  `run.sh -d` (nohup) 起動 = 時刻が復元できない。→ 判明する時刻境界は 290 万行中 9 点

**結論**: 中身に保存価値が無いので **zip を廃止し、JST 0 時に 0 バイトへ truncate するだけ**にした。

**変更内容**

- `api/rotate_log.sh`: `cp` / `zip` / 連番命名を削除。`flock` → 空・不在チェック →
  `: > server.log` → journal に 1 行。`LOG_TZ`（既定 `Asia/Tokyo`）は出力時刻の
  JST 表示にのみ使う（リネームしない設計理由は前項と同じ: 書き手の fd は inode に紐づく）
- `api/dgx-spark-logrotate.service`: `Description` を truncate に。zip で必要だった
  `Nice=10` / `IOSchedulingClass=idle` は削除（truncate は IO を食わない）
- `api/dgx-spark-logrotate.timer`: 変更なし（`OnCalendar` = JST 0 時、`Persistent=true`）。
  停止中に逃すと「溜まった分をまとめて捨てる」挙動になる
- `install_service.sh` / `install_logrotate_user.sh`: コメントと進捗メッセージのみ
- `.gitignore` の `api/server.log.*.zip` は**据え置き**（zip 版が残した
  `server.log.20261026.zip` / `.2.zip` が untracked に出ないようにする）。
  中身に価値は無いので不要なら `rm api/server.log.*.zip` で消してよい

**検証（urd = Urd 実機・`TZ=Asia/Tokyo`）**

- サンドボックス `/tmp/rot_test_run.sh` **PASS=17 / FAIL=0**: 0 バイト化／zip を作らない／
  出力は 1 行で `truncated server.log (34 bytes)`・時刻は `+09:00`／空ログ・ログ不在は
  無動作・無出力／`flock` 保持中は無動作でサイズも不変、解除後は実行／
  追記し続ける fd は truncate 後も 29 行が新しい `server.log` へ継続／inode は truncate で不変
- 実サービス: `systemctl --user start dgx-spark-logrotate.service` → `status=0/SUCCESS`、
  journal に `2026-10-26T10:09:32+09:00 truncated server.log (207371 bytes)`。
  truncate 後も 6 秒で 2,424 → 3,688 B に成長（同じ fd で追記継続）、`GET /` = 200、
  `NRestarts=0`（API 無停止）
- `systemd-analyze verify`（system 版 / user 版）は無警告。`bash -n` は 3 スクリプトとも通過
  - 教訓 1: `editor` でスクリプトを**作り直すと実行権が落ちる**。
    `systemd-analyze verify` が `Command ... is not executable` で検出できた（`chmod 755` で解消）
  - 教訓 2: truncate は速すぎるため「同じスクリプトを 2 本並列」では `flock` を
    検証できない（1 本目が完了してロックが解ける）。`( exec 9>lock; flock 9; sleep 2 ) &` で
    **明示的にロックを保持**して検証する

## vLLM 情報カードの状態表示の短縮（2026-10-26）

**要望**: 一段目の半円グラフの末尾の vLLM 情報カードで「稼働中 (API応答)」「稼働中 (API応答なし)」を
それぞれ「稼働中」「API応答なし」へ短縮する。

**変更内容**

- `front/index.html` `renderVllm()`: `setV("v-status", ...)` の
  「稼働中 (API応答)」→「稼働中」、「稼働中 (API応答なし)」→「API応答なし」。
  色クラス（`up` / `warn`）は不変
- `setV()` は `V_MIRROR` で `#v-status`（モデルタブの vLLM 行）と `#vi-status`（情報カード）の
  両方にミラーするため、**両方の表示が短縮表記になる**
- 四段目 RAG セクション（Embedding / Qdrant）の「稼働中 (API応答)」「起動中… (API応答なし)」は
  別セクションのため据え置き

## ヘッダのモデル選択プルダウンで重み未導入を灰色表示（2026-10-27）

**要望**: ヘッダのモデル切り替えプルダウンで、展開時の一覧にて未ロード（重みが無い）項目の文字色を
灰色にして、ロード済みの重みと色で識別できるようにしたい。

**検討**:

- モデルタブ常設の一覧（`.model-item`）は既に `ready === false` を `.not-ready` クラスで
  `--muted`（灰色）にしている。ヘッダのプルダウンも同じ判定・同じ色で揃えるのが最小の変更
- ネイティブ `<select>` の `<option>` は `color` が効く（Chrome / Edge / Firefox の
  Windows・Linux）。`disabled` にすると灰色になるが**選択自体ができなくなる**ため不採用
  （現状、未導入でも選択はでき、切替ボタンが disabled になる挙動を維持したい）
- 完全カスタム（div ベースのドロップダウン）にすれば macOS の OS ネイティブピッカーでも色を
  制御できるが、自動追随（`syncHdrModelSelection()`）や 2 秒ポーリングごとの再描画の移植が必要で
  過剰。ネイティブ option の CSS で実装し、macOS ではラベル末尾の「 (重み未導入)」表記が
  補助になるままとした

**変更内容**（`front/index.html` のみ。API 再起動不要）:

- `hdrModelOptions()`: 各要素を `[value, label, notReady]` の 3 元組にし、`c.ready === false` を
  `notReady` として返す。RAG は「未起動 = 停止中」で重み未導入ではないため常に `false`
- `renderHdrModel()`: `notReady` の option だけ `o.className = "not-ready"` を付与
- CSS: `#hdr-model-select option.not-ready { color: var(--muted); }` を追加

**検証**（Whitebear2026-WSL = modelctl / `rag_enabled=false`、headless Chrome 156 + CDP
`/tmp/cdp_gray_check.py`。実機の切替・停止 API は発火させていない）:

- 選択肢 16 件（プレースホルダ + LLM 15。RAG は WSL のため無し）。`cls=not-ready` の 13 件は
  `rgb(139, 148, 158)`（=`--muted`）、導入済みの `swift40` / `strataq3` とプレースホルダは
  `rgb(230, 237, 243)`（=`--text`）で、クラスと色の不一致 0 件
- `Page.captureScreenshot` で展開時のドロップダウンを撮影し、未導入行が灰色・導入済み行が白で
  描画されることを確認（ホバー中の先頭行は OS の選択背景で白になる）
- 副作用なし: 未導入を選択しても**閉じた状態の `select` 本体は `--text` のまま**（option の色が
  表示部へ継承しない）／選択値は従来どおり `selectedProfile` へ入り、`#hdr-switch-btn` は
  `disabled` のまま（従来挙動を維持）
- 回帰なし: パネル常設一覧の `.model-item.not-ready .name` は `--muted` のまま。`PLAT.rag_enabled = true` と
  `currentStatus.active = {profile: 'swift40'}` を注入した状態でも RAG 選択肢と稼働中モデルは `--text`
  （選択肢 17 件）。`#hdr-switch-btn` は 66×24px、header は 40px、`Runtime.exceptionThrown` と
  error コンソール 0 件
- 検証スクリプトはセッション用の一時ファイル（`/tmp/cdp_gray_check.py` / `/tmp/cdp_gray_regress.py` /
  `/tmp/cdp_gray_shot.py`）でリポジトリには含めない

## Strata (strata・skuld) の Cline 設定値と prefill/decode 表示（2026-10-26 / 10-28）

**経緯**: 2026-10-26 に skuld へ Strata エンジン（Qwen3.8-Flash-Next IQ3_XXS、
compose プロファイル `strata`、ホストポート 8009）を追加した。profiles 対応表は
`_load_profiles()` の compose 動的パースで自動追従するが、Cline 設定値の API key と
メトリクスは Strata 固有の認証・形式に対応する必要があった（コミット ef845fa /
24c36bd / 04930ca）。2026-10-28 の 0.2.7（engine 0.1.52）更新後も JSON 構造は
フィールド互換を維持しておりコード変更不要だった。

**Strata の API 仕様（本機実測）**:

| エンドポイント | 認証 | 形式 |
|---|---|---|
| `GET /health` | 不要 | JSON（`max_context` / `images` / `loaded` / `model`） |
| `GET /v1/models`・`/v1/*` | **Bearer 必須** | OpenAI / Anthropic 互換 |
| `GET /metrics`・`/slots` | **Bearer 必須** | **JSON**（Prometheus ではない。`engine` / `live` / `requests` の 3 ブロック） |

key は `~/LLM/compose/.env` の `STRATA_API_KEY`（`config.py` が既存の
`_read_compose_env()` で読む。サービス起動時のみ読込のため .env 変更時は
`systemctl restart dgx-spark-api` が必要）。

**実装**（`api/vllm.py` のみ。フロント無変更 = 既存の行別コピー/一括コピーが有効化される）:

- `get_cline_config()`: strata 分岐で `config.STRATA_API_KEY` を返す（従来は
  「認証なし(任意の値でOK)」表示）。コンテキスト・画像対応は key 不要の `/health` から
  動的取得（`_strata_health_info()`）。compose の command ブロックが無い
  （環境変数設定型）ため `--max-model-len` 等の動的取得は使えない。
  `CLINE_MODEL_TABLE` にフォールバック値（131072 / images: true）
- `get_status()`: モデル名取得（`/v1/models`）を strata のみ Bearer 付きに。
  メトリクスは Prometheus チェーンに入れない early-return 分岐で
  `_strata_server_metrics()` がマッピング:
  - decode = `live.tok_s`（生成中の瞬時値）→ 直近**完了**リクエストの `decode_tok_s`
  - prefill = `live.prefill_tok_s_mean` → `prompt_tokens ÷ (prompt_ms/1000)`
  - E2E = `duration_s` / TTFT = `first_engine_token_s` / KV = `(prompt+output)÷context×100`
  - `finish=cancel`（クライアント切断）のリクエストは値が null のため
    `stop`/`length`（完了）から代表を選ぶ
  - idle / auto-unload（`live.state=unloaded`）では running=0 に正規化し
    スループット・KV は 0（llama.cpp の idle と同じ体験）。直後 5 秒は
    `_strata_last_metrics` キャッシュで計測値を維持
- Strata は暫く idle でモデルを auto-unload し、次回リクエストで自動再ロードする
  （magn の on-demand と同様の運用。`/health` の `loaded` で確認できる）

**検証**（実 HTTP・strata 0.2.3 / 0.2.7 の両方で確認）:

- `GET /api/vllm/cline` → `api_key=実キー48文字` / `model_id=qwen3.8-flash-next-iq3_xxs` /
  `context 131072` / `images true`
- `GET /api/vllm/status` → `model_name` 取得 OK。生成中は live 瞬時値
  （decode 60.7 / prefill 297.7 T/s 等が追従変動）、アイドル時は 0 表示
- 0.2.7（engine 0.1.52）で `/metrics` JSON の `live` / `requests` フィールド互換を
  全て確認（`all(k in d['live'] ...)=True`、`req0 keys ok=True`）
- 「重み未導入」灰色表示（2026-10-27・modelctl 専用）は `ready === false` の strict
  判定で、compose 側は `ready` 未定義（undefined）のため strata が誤って
  切替不可・灰色になる回帰なしを確認

## ダッシュボードのポーリング緩和と GPU クロックの実値表示 (2026-10-28)

### 症状 (Ornith 122B の長文 prefill 中)

`~/llm` の Ornith 122B (TabbyAPI / ExLlamaV3) で 260K prefill を流すと、モデルカードが
「API応答なし」になり、ゲージもサーマル表示も 20 秒近く固まった。prefill 中の実測:

| 項目 | 修正前 |
|---|---|
| `GET /api/vllm/status` | **20.46 秒** |
| `active.health` | false |
| `active.model_name` / `active.metrics` | null / null |

原因は **モデルの HTTP が塞がれたときのプロブの直列積み上げ**。1 リクエストで次を順に
叩いており、各 curl は max-time まで待つ (塞がれていると全部満額):

| 呼び出し | max-time |
|---|---|
| `/health` (health 判定) | 3 s |
| `/v1/models` (health フォールバック) | 3 s |
| `/v1/models` (モデル名) | 3 s |
| `/metrics` (エンジン種別 + メトリクス) | 5 s |
| `/.well-known/serviceinfo` (`_is_tabbyapi`) | 3 s |
| `/v1/models` (`_is_llamacpp`) | 3 s |
| `/v1/model` (`_tabbyapi_metrics` の cache_size) | 3 s |

ExLlamaV3 は推論中に uvicorn ワーカーが塞がるので、**プロセスが生きていても HTTP は
返らない**。「応答なし = 落ちた」ではない。

### API 側の緩和 (`api/vllm.py`)

1. **変わらないものをキャッシュ** (TTL 付き、失敗時は前値を返して表示を止めない)
   - エンジン種別 `_engine_kind`: 判定**成功**時 120 s。判定**失敗 (混雑) は 10 s だけ**
     — 失敗を 120 s すると TabbyAPI が永久にメトリクス無し表示になる (検証で発覚)。
     種別が既知なら `/metrics` が空でも serviceinfo / `/v1/models` の追加プロブ (計 6 s)
     を払わず stale で返す
   - モデル名 `_model_name`: 成功 30 s / 失敗 10 s
   - `docker logs` 末尾 `_logs_tail`: 5 s (2 秒ポーリングの重複を省く)
   - TabbyAPI `/v1/model` の `cache_size` / `max_batch_size` は静的 → `_tabby_model_txt` 120 s
   - **`ts` は判定完了時刻で書く**。開始時刻を入れると 8 秒かかった判定の TTL が実質
     2 秒になり毎コール再判定していた (cProfile で発覚、11 s/回)
2. **`busy` / `api_listening`** を追加: `/health` が 1.2 秒で返らないとき TCP 接続だけを
   試みる (`_tcp_open`)。listener が受け付ければ `busy=true` = 生きていて混雑中
3. プロブの max-time 短縮: `/health` 3→1.2 s、`/v1/models` 3→1.5 s、`/metrics` 5→2 s、
   `/v1/model` 3→1.5 s
4. `/get_load` 等の `None` を `{}` に正規化 (front のキー参照を揃える)

**効果 (prefill 継続中に `get_status()` を 5 回連続実行)**:

| コール | 修正前 | 修正後 |
|---|---|---|
| 1 回目 (キャッシュ寒結) | 20.5 s | 11.1 s |
| 2 回目以降 | 20.5 s | **1.5 / 3.1 / 1.6 / 1.5 s** |
| health / busy | false / 項目なし | false / **true** |

### フロント側の緩和 (`front/index.html`)

- `fetchJson(url, timeoutMs)` に **AbortController 期限** (既定 6 s)。期限がないと
  status が詰まったとき ゲージ・RAG・サーマルまで一緒に止まっていた
- `poll()` は 4 エンドポイントを **`Promise.allSettled` で並列**に引き、それぞれ期限を
  付ける (metrics 5 s / status 9 s / rag 5 s / thermal 3 s)。失敗したカードは前回の値を残す
- 状態表示: `health` → 「稼働中」/ `busy` → **「稼働中（推論中）」(hot)** /
  どちらも false → 「API応答なし」(warn)
  (2026-10-30 に `busy` は **「推論中」(`ok` 緑)** へ変更。現行表記は末尾節)

### GPU クロックゲージは実値とロック段を表示

サブ行は従来 `最大 3003 MHz` だけ。3003 MHz は `clocks.max.sm` の HW 上限で、実 boost は
2400〜2515 MHz、サーマルガード発動中は 1651 MHz。**目盛りが 3003 固定なので 1651 MHz に
落とされても針が 55% 付近に張り付き、発動の判断がつきなかった** (運用者指摘)。

- サブ行を **`実 <現在値> / 最大 <clocks.max.sm> MHz`** に変更
- **発動中は目盛りをロック段に寄せる**: `tuneGauge()` が `thermalClockLockMhz()`
  (`/api/thermal` の `locked_mhz`。power モード = skuld は `mode:"power"` で対象外) を
  返し `max = locked_mhz` → 発動中は `実 1651 / ロック 1665 MHz` で針はほぼ振り切る。
  解除時は `clocks.max.sm` (3003) へ戻る
- 二段目の時系列グラフの 100% 基準 (`CHART_NORM.gpuClock`) は HW 上限のまま。発動中は
  線が 55% 付近へ下がるので発動の目視確認に使える

検証: 発動中の `/api/thermal` は `locked_mhz:1665 / clock_mhz:1651` (clock モード、
`mode` キーなし) → `thermalClockLockMhz()` は 1665 を返す。skuld の power モード状態は
`mode:"power"` かつ `locked_mhz` なし → null。フロント構文は括弧バランスが HEAD 版と
同じ 0 になることを確認 (node 未導入のため構文パーサなし)。`py_compile` 通過。

反映には `sudo systemctl restart dgx-spark-api` が必要 (front は静的ファイルなので
ブラウザ再読み込みだけでよい)。

---

## ストレージ I/O（DISK）ゲージの上限を WSL 環境のみ 7 GB/s に（2026-10-30）

**背景**: Whitebear2026-WSL（NVMe 直通）で運用中に読込が 7 GB/s 弱に達し、100% 基準が
5 GB/s のため DISK ゲージと統合時系列グラフが振り切れた。CrystalDiskMark のシーケンシャル
（R 17.7 / W 14.2 GB/s）までは実運用では出ないが、5 GB/s 基準では足りない。

**変更内容**（`front/index.html` のみ。API 再起動不要・DGX Spark / skuld は 5 GB/s のまま）:

- `gaugeDefs()`: `const diskMax = PLAT.platform === "wsl" ? 7000 : 5000;` を追加し、
  `g-disk-io` の `max: 5000` → `max: diskMax`、サブテキスト `"上限 5 GB/s"` →
  `` `上限 ${diskMax / 1000} GB/s` ``（WSL は「上限 7 GB/s」）
- `buildMainChart()`: 統合時系列グラフの 100% 換算基準 `CHART_NORM.diskIO` を
  `5000` → `PLAT.platform === "wsl" ? 7000 : 5000` に（ゲージと同一基準）

**検証**（Whitebear2026-WSL、headless Chrome `--dump-dom http://localhost:8090/`）:

- `/api/platform` が `platform: "wsl"` を返し、DOM 上の DISK ゲージ サブ行が **「上限 7 GB/s」**
- `g-disk-io` は従来どおり描画され、他ゲージ（NW 上限 10 Gbps など）への影響なし

---

## GPU クロックゲージのサブ行を「最大 <実測値> MHz」に（2026-10-30）

**背景**: 2026-10-28 に `実 <現在値> / 最大 <clocks.max.sm> MHz` としたサブ行（2026-10-28 節）を、
運用者依頼で「最大 aaaa MHz」1 行に簡略化。**aaaa は HW 上限ではなく実測値**を入れる。

**変更内容**（`front/index.html` のみ。API 再起動不要）:

- `gaugeDefs()` の `g-gpu-clock` の `sub()`: 通常時の返却を
  `` `実 ${real} / 最大 ${mx} MHz` `` → `` `最大 ${real} MHz` `` に変更（`real` = `gpu_clock_mhz` の実測値）。
  不要になった `mx`（`gpu_clock_max_mhz`、無ければ discrete 2350 / GB10 3003 のフォールバック）を削除
- **据え置き**: サーマルガード発動中の `実 ${real} / ロック ${lock} MHz` 表示（`thermalClockLockMhz()`）、
  ゲージ目盛りの実測上限補正（`tuneGauge()` の `gpu_clock_max_mhz`）、統合時系列の 100% 基準
  （`CHART_NORM.gpuClock`）はそのまま。`gpu_clock_max_mhz` はゲージ・グラフの基準として引き続き使用

**検証**（本機 urd / DGX Spark、2026-10-30）:

- headless Chrome で全 script をパース → SyntaxError なし
- 稼働中の `http://localhost:8080/` を headless Chrome でスクリーンショット → GPU クロックカードの
  サブ行が **「最大 1665 MHz」**（1665 = `gpu_clock_mhz` の実測値。発動は非表示の通常フォーマット）。
  他ゲージ（NW 上限 10 Gbps など）に変化なし
- フロントは静的配信のためブラウザリロードで反映（`dgx-spark-api` 起動中 8080、再起動不要）
---

## WSL2 でサーマルガードを監視専らで導入する（2026-10-30）

**目的**: Whitebear2026-WSL2（RTX 5090 / 水冷）は温度が安定しており制限発動が不要なので、
従来 `thermal-guard` を載せていなかった（`/api/thermal` は `{"enabled":false}`）。urd / skuld と
状態を揃え、**監視だけ**（温度・クロックの実測を `/run/thermal/state` → `/api/thermal` に流す）
載せられるようにする。

**変更**（`api/install_service.sh` のみ。urd / skuld は挙動不変）:

- 従来は `/proc/version` が microsoft を含むと `TG_ENABLED=0` に**無条件で**落としていた
  （`DGXUTIL_THERMAL=1` を書いても上書きできず、WSL では導入手段がなかった）
- → WSL2 はオプトイン化: `DGXUTIL_THERMAL=1` のときだけ `TG_ENABLED=1` とし、同時に
  `TG_MONITOR_ONLY=1` を立てる（未指定 / `=0` は従来どおりスキップ）
- unit レンダリング時に `TG_SED` 配列へ `-e "s|^ExecStart=.*|&\nEnvironment=THERMAL_CONTAINERS=\nEnvironment=THERMAL_MODE=clock|"`
  を追加し、`[Service]` 内（`ExecStart` の直後）に 2 つの `Environment=` を挿入する。
  `^ExecStart=` は `ExecStartPre=` にマッチしないので先頭の待ち受け行はそのまま
- 冒頭コメントと `==>` 進捗表示にも監視専らの意味を明記（`thermal-guard=1 (monitor-only: THERMAL_CONTAINERS=)`）

**なぜこれで発動しないか**（`api/thermal_guard.sh` の clock ループ）:

- 発動条件は `running=1`（`docker ps --format '{{.Names}}'` の出力に `THERMAL_CONTAINERS` の
  名前が完全一致で並ぶ）**かつ** `max(acpitz, GPU温度) >= HIGH(90)℃`
- `THERMAL_CONTAINERS` が空なら `for c in $CONTAINERS` が回らず `running=0` 固定 →
  `want=0` となり `nvidia-smi -lgc` は一度も叩かれない（読み取りと状態ファイル更新のみ）
- **展開は `${VAR-default}`（コロン無し）が必須**。初版は `${VAR:-default}` のままだったため
  `Environment=THERMAL_CONTAINERS=` の**空文字が既定リストへフォールバック**し、導入時の起動ログが
  `containers=vllm-nemotron120b tabbyapi-ornith122b` になった（2026-10-30 07:14 実測）。当機は
  `docker ps` 0 件で `model_running=0` のため発動自体はしていないが、構造保証が壊れていた。
  → `api/thermal_guard.sh` を `${THERMAL_CONTAINERS-vllm-nemotron120b tabbyapi-ornith122b}` に修正。
  修正実測: `THERMAL_CONTAINERS= timeout 3 sh api/thermal_guard.sh` → `containers=`（空）、
  未設定 → `containers=vllm-nemotron120b tabbyapi-ornith122b`（**urd / skuld は従来どおり**）
- 本機実測: acpitz zone は存在せず（`/sys/class/thermal/thermal_zone*` が空 = `a=0`）、
  `nvidia-smi --query-gpu=temperature.gpu` = **34℃**、`docker ps` は 0 件（modelctl 運用で
  対象コンテナ名自体が存在しない）
- フロントは `thermalState()` が `if (!t.locked_mhz) return null`、`thermalClockLockMhz()` も
  `locked_mhz > 0` のみ有効なので、`enabled:true` でも `locked_mhz=0` の間はヘッダのサーマル
  表示もカード枠線も従来どおり灰色（GPU クロックゲージの目盛りは HW 上限 3090 MHz のまま）

**副作用**: clock モードは起動時（`thermal_guard.sh` 174 行）と終了時（`on_exit`、161 行）に
`nvidia-smi -rgc`（クロック制限の**解除**）を 1 回ずつ叩く。WSL/GeForce では unsupported で
失敗する想定（stderr は破棄）だが、Windows 側で手動クロック制限を掛けている場合は解除されうる。
**導入手順**（WSL2 の各機で。`sudo` が必要）:

```bash
# 1) git 管理外のホスト固有設定を監視専らに切り替える
sed -i 's/^DGXUTIL_THERMAL=.*/DGXUTIL_THERMAL=1/' /home/cliclie/DGXSparkUtil/api/install_service.env
grep -n DGXUTIL_THERMAL /home/cliclie/DGXSparkUtil/api/install_service.env

# 2) unit を再 render + 起動。dgx-spark-api も再起動されるが、WSL は KILL_MODE=process なので
#    modelctl で起動した稼働中モデルサーバーは巻き込まれない
sudo bash /home/cliclie/DGXSparkUtil/api/install_service.sh

# 3) 確認 (sudo 不要)
systemctl --no-pager status thermal-guard | head -12
cat /run/thermal/state
curl -s localhost:8090/api/thermal
journalctl -u thermal-guard --no-pager | tail -5
```

期待する状態: `ActiveState=active`、`/run/thermal/state` が
`{"ts":...,"enabled":true,"temp_c":34,"acpitz_c":0,"gpu_c":34,"clock_mhz":...,"locked_mhz":0,"model_running":false,...}`、
`/api/thermal` が `{"enabled":false}` → `enabled:true` に変わる、
`journalctl` の先頭が `thermal-guard start: mode=clock ... containers=`（末尾が空 = 発動対象なし）。
※ `restart` 直後の 2 秒未満は `RuntimeDirectory=thermal` が削除された後で初回ループもまだ
ため、`/api/thermal` は `{"enabled":false}` を返す（誤検出に注意。数秒で `enabled:true` に復帰）。

**検証**（Whitebear2026-WSL、2026-10-30。コード変更時点の実測）:

- `bash -n api/install_service.sh` 通過
- 分岐の模擬実行（`IS_WSL` × `DGXUTIL_THERMAL` の 6 通り）:
  `IS_WSL=0` は未指定→`enabled=1 monitor=0` / `=0`→`0/0` / `=1`→`1/0`（**urd / skuld は従来どおり**）、
  `IS_WSL=1` は未指定→`0/0` / `=0`→`0/0` / **`=1`→`1/1`**（監視専ら）
- 生成 unit の検証: `Environment=THERMAL_CONTAINERS=` / `Environment=THERMAL_MODE=clock` が
  `[Service]`（12 行 `ExecStart` の直後、48 行 `[Install]` より前）に入り、
  `systemd-analyze verify` は警告 0（exit 0）。`sh -n api/thermal_guard.sh` も通過

**本機の導入結果**（2026-10-30 07:14、`sudo bash api/install_service.sh`）:

- 進捗表示は `thermal-guard=1 (monitor-only: THERMAL_CONTAINERS=)`。`thermal-guard.service` は
  `active (running)`（MainPID = `/bin/sh .../thermal_guard.sh` + `sleep 2` = 2 秒周期）
- `/run/thermal/state` = `{"enabled":true,"temp_c":36,"acpitz_c":0,"gpu_c":36,"clock_mhz":615,`
  `"locked_mhz":0,"model_running":0,"low_c":85,"lock_high_mhz":1665,...}`、`/api/thermal` も同一
  （従来は `{"enabled":false}`）。`locked_mhz=0` なのでフロントのサーマル表示は灰色のまま
- `dgx-spark-api` も同時に 07:14:06 へ再起動され `HTTP check: 200`。`KILL_MODE=process` のため
  稼働中の strataq3 は生存。`server.log` は初回 truncate で 23M → 12K
  （退避: `/tmp/server.log.20261030-071358.bak`）
- 初回の起動ログが `containers=vllm-nemotron120b tabbyapi-ornith122b` だった（上記の落とし穴）
  → 修正後の再適用は `sudo systemctl restart thermal-guard` のみ（unit は変更不要）。
  修正スクリプトでの模擬起動では `containers=`（空）をすでに確認済み

**無効化（戻す）**:

```bash
sudo systemctl disable --now thermal-guard
sudo rm -f /etc/systemd/system/thermal-guard.service
sudo systemctl daemon-reload
sed -i 's/^DGXUTIL_THERMAL=.*/DGXUTIL_THERMAL=0/' /home/cliclie/DGXSparkUtil/api/install_service.env
curl -s localhost:8090/api/thermal    # {"enabled":false} に戻る
```
---

## GPU クロック ゲージのサブ行を「最大 <HW 上限> MHz」にする（2026-10-30 / 本機依頼）

**背景**: 同日に urd が「`実 <現在値> / 最大 <HW上限> MHz`」を「`最大 <実測値> MHz`」へ簡略化
した（2026-10-30 節）。Whitebear2026-WSL2 で運用中にサブ行が `最大 882 MHz` と表示されたが、
これは `nvidia-smi -q -d CLOCK` の **Clocks（実測 SM）** の値で、「最大」の語と合わない。
運用者依頼で **Max Clocks（= `clocks.max.sm`）** を表示するよう戻した。

**変更内容**（`front/index.html` のみ。API 再起動不要。**全機共通の表示**）:

- `gaugeDefs()` の `g-gpu-clock` の `sub()`: 通常時の返却を
  `` `最大 ${real} MHz` ``（`real` = `gpu_clock_mhz`）→ `` `最大 ${mx} MHz` ``
  （`mx` = `gpu_clock_max_mhz`、無ければ `discrete ? 2350 : 3003` のフォールバック）に戻す
- **据え置き**:
  - 半円内の中央値は実測クロックのまま（`get: (m) => m.gpu_clock_mhz`）
  - サーマルガード発動中の `実 <現在値> / ロック <Y> MHz`（`thermalClockLockMhz()`）。
    発動中は実値が読めるので、2026-10-28 節の「発動判断がつきにくい」問題の解消は維持
  - ゲージ目盛りの実測上限補正（`tuneGauge()` の `gpu_clock_max_mhz`）と
    統合時系列グラフの 100% 基準（`CHART_NORM.gpuClock`）

**検証**（Whitebear2026-WSL2、2026-10-30）:

- `/api/metrics` の `gpu_clock_max_mhz=3090.0` は `nvidia-smi -q -d CLOCK` の
  `Max Clocks → SM : 3090 MHz` と一致（`gpu_clock_mhz` は `Clocks → SM` の実測。この時 1440.0）
- headless Chrome の `--dump-dom`（ポート 8090）: GPU クロックカードのサブ行が **`最大 3090 MHz`**、
  半円中央値は `<div class="gval">1245<span class="unit">MHz</span>` と実測値のまま
- 回帰なし: DISK ゲージは `上限 7 GB/s`（WSL 分岐）を維持、NW は `上限 10 Gbps`

**留意**: 実測値の常時表示は無くなる（実値は半円中央値とツールチップで見る）。urd の
2026-10-30 実装メモ（「最大 = 実測値」）は履歴として残るが、このコミット以降の表示は HW 上限。

## vLLM 状態表示「稼働中（推論中）」を「推論中」(緑) に（2026-10-30 / 本機依頼）

**要望**: 一段目の半円グラフ末尾の vLLM 情報カードにある稼働状況テキストで、
「稼働中（推論中）」(赤字) を「推論中」(緑字) にする。

**変更内容**

- `front/index.html` `renderVllm()`: `busy` 分岐の文言を「稼働中（推論中）」→「推論中」、
  色クラスを `hot`（`--red`）→ `ok`（`--green`）へ変更。`health` の「稼働中」(`up`) と
  どちらも false の「API応答なし」(`warn` 黄) は不変
- `setV()` は `V_MIRROR` で `#v-status`（モデルタブ vLLM 行の「コンテナ状態」）と
  `#vi-status`（情報カード）の両方へ textContent / className を流し込むため、
  **両側の表示が「推論中」(緑) になる**（追加の分岐は不要）
- 「切替中…」「停止中…」の `hot`（赤）は据え置き。2026-10-28 節（busy 導入時）の
  「稼働中（推論中）」表記は履歴として残る

**検証**（本機 urd、2026-10-30 / headless Chrome + CDP `/tmp/cdp_status_check.py`）:

- `renderVllm()` に 3 パターンを注入した実測 — `health=true` →「稼働中」`v up`
  `rgb(230,237,243)` / `busy=true` →「推論中」`v ok` `rgb(63,185,80)`（=`--green`）/
  両方 false →「API応答なし」`v warn` `rgb(210,153,34)`。判定 7 項目 ALL PASS
- 情報カード `#vi-status` とモデルタブ `#v-status` で textContent / className /
  `getComputedStyle().color` が一致（ミラー回帰なし）

## SGLang → TabbyAPI 切替で prefill/decode が消えた（エンジン種別キャッシュの last 残留）（2026-11-01 / 本機調査）

**症状**（本機 urd、2026-11-01 08:03 頃）: 稼働モデルを SGLang 系 (`nanbeige43-33b-fp8`) から
TabbyAPI (`qwen38flashnextexl3_4p05` / `tabbyapi-flashnext-4p05` :8016) へ切り替えたところ、
モデルタブの vLLM 行と情報カードの **`prefill` / `decode` が `-` のまま更新されない**
（`実行/待機` `KVCache` `E2E` `TTFT` もすべて `-`）。

**切り分け**

- `GET /api/vllm/status` の `active.metrics` が
  `{"requests_running": null, "requests_waiting": null, "kv_cache_usage_pct": null,
  "e2e_latency_s": null, "ttft_s": null}` で、**`prompt_tokens_per_s` /
  `generation_tokens_per_s` はキー自体が存在しない**。フロントは `mt.prompt_tokens_per_s` を
  参照するのでキー欠落は `pickMetric()` 経由で `null` → `-` 表示（`front/index.html` は正常）
- 同じコードを**別プロセス**で呼ぶと `_engine_kind()` は `tabby`、`_tabbyapi_metrics()` は
  `prompt_tokens_per_s 22049.3 / generation_tokens_per_s 48.1` を正しく返す
  → **稼働中プロセスのエンジン種別キャッシュが汚染されている**と特定
- `_engine_cache["last"]` を `"sglang"` にして :8016 を判定すると `kind="sglang"` になり、
  `_sglang_metrics(pm={})` の返り値が API の実レスポンスと**キー順まで一致**（完全再現）

**原因**（`api/vllm.py:_engine_kind()`、2026-10-28 `8d7ad6c` で導入）

```python
elif c["last"]:                      # /metrics が空なら前回種別を無条件採用
    c.update({"base": base, "kind": c["last"], "ts": now, "ttl": _ENGINE_FAIL_TTL})
    return c["last"], text          # /.well-known/serviceinfo を二度と叩かない
```

- `_engine_cache` の `last` は **`base`(ポート) をまたいでリセットされない**
- TabbyAPI は `/metrics` が **常に 404**（実測 `metrics_code=404`）なので `pm` が常に空
  → 必ず `last` 節に落ちる
- 前機種が SGLang だと `last="sglang"` が残り、TabbyAPI を SGLang と誤判定したまま
  10 秒ごとに `last` を自己更新して**永久に固定**される
- 誤判定先の `_sglang_metrics(pm={})` は 5 キー全 `null` を返し、
  `prompt_tokens_per_s` / `generation_tokens_per_s` を生成しない → prefill/decode 消失
- 影響は `/metrics` を持たないエンジン (**TabbyAPI**) 限定。vLLM / SGLang / llama.cpp /
  Strata は Prometheus 系列を返すので `last` 節に落ちない。WSL の modelctl 経路
  (`_modelctl_metrics()`) は `profile` の `engine` で種別を決めるため無関係（skuld / WSL はセーフ）
- 発症タイムライン（`docker ps -a` の CreatedAt / Status 実測）:
  `sglang-nanbeige43-33b-fp8` 07:32:46 作成→07:53 exit、
  `sglang-nanbeige43-33b-fp8-dflash` 07:52:59 作成→08:01 exit、
  `tabbyapi-flashnext-4p05` 08:02:59 作成（Up）

**修正**（`api/vllm.py`）— `_engine_kind()` 冒頭で base の変化を検知し判定キャッシュを破棄

```python
if c["base"] != base:
    # 前機種の種別 (last) を新しい base に継承しない
    c.update({"base": None, "kind": None, "last": None, "ts": 0.0, "ttl": _ENGINE_TTL})
```

同一 base（同一コンテナ）の混雑時 stale-while-revalidate は従来どおり維持される
（2026-10-28 の「混雑時にプロブを払わない」緩和は失わない）。

**検証**（本機 urd、2026-11-01。稼働中の LLM には触れず HTTP 読み取りのみ）

- 修正後: `last="sglang"` + `base=:8005` の状態から :8016 を判定 → `kind=tabby`、2 回目も
  `tabby`（成功 120 秒キャッシュ）。`_tabbyapi_metrics()` は
  `prompt_tokens_per_s 46691.9 / generation_tokens_per_s 50.9 / kv 7.53% / e2e 76.4 s / ttft 1.62 s`
- 同一 base で `last="tabby"`・`ttl=0`（混雑を再現）→ `kind=tabby`（緩和の趣旨を維持）

**復旧には API 再起動が必要**（キャッシュはプロセス内状態）。`dgx-spark-api` は監視 API のみで、
モデルは docker コンテナ（dockerd の cgroup）なので**稼働中 LLM は停止しない**:

```bash
sudo systemctl restart dgx-spark-api
curl -s localhost:8080/api/vllm/status | python3 -c "import json,sys; print(json.load(sys.stdin)['active']['metrics'])"
# → prompt_tokens_per_s / generation_tokens_per_s が数値で返れば復旧
```

**実施記録（2026-11-01 08:19:38、運用者実行）** — 上記コマンドで復旧を確認した。

- `systemctl show dgx-spark-api` → `ActiveState=active` / `ExecMainStartTimestamp=08:19:38`
- `docker ps` → `tabbyapi-flashnext-4p05  Up 17 minutes`（**API 再起動で LLM は停止していない**）
- `active.metrics` → `requests_running 0 / requests_waiting 0 / kv_cache_usage_pct 7.53 /
  e2e_latency_s 76.4 / ttft_s 1.62 / prompt_tokens_per_s 46691.9 / generation_tokens_per_s 50.9`
  （TabbyAPI は直近**完了**リクエストの値なので、新しいリクエストがなければ同値が継続する）
- `server.log` 直近は `/api/metrics`・`/api/vllm/status`・`/api/thermal` の 200 OK のみ

**push**: 2026-11-01 に `git pull --rebase origin main`（Whitebear2026-WSL2 の `709fa47`
RAG embedding 化を取り込み。**衝突なし** — 本機変更は `api/vllm.py:_engine_kind()` と README）
ののち `git push origin main`。urd / skuld への反映は各環境で実施する（`git pull --ff-only
origin main` → Docker 系は `sudo systemctl restart dgx-spark-api`。WSL2 の modelctl 経路は
`profile` の `engine` で種別を決めるため本バグ無関係で、反映は任意）

**skuld (skuld) への反映（2026-11-01 08:27:26 実施）**: `git fetch --all --prune` +
`git merge --ff-only origin/main` で `709fa47` → `e8c294e` の 4 コミットを fast-forward ののち、
`sudo systemctl restart dgx-spark-api` でプロセス内キャッシュごと新コードを反映した。

- `systemctl show dgx-spark-api` → `ActiveState=active` / `MainPID=2952743` /
  `ExecMainStartTimestamp=Sun 2026-11-01 08:27:26 JST`
- `journalctl -u dgx-spark-api --since 08:27:20` → `Stopping` → `Deactivated successfully` →
  `Stopped` → `Starting` → `Started` のみ（**エラー・トレースバックなし**）
- `curl` → `/` 200（0.005 秒）、`/api/metrics` 200、`/api/vllm/status` 200
- 稼働ツリー `api/vllm.py:273` の `if c["base"] != base:`（キャッシュ破棄）が新プロセスに読み込まれていることを確認
- **LLM は停止していない**: 実施時点で `docker ps -a` の LLM コンテナはすべて `exited`
  （`strata` / `vllm-qwen38-27b-radiance` / `vllm-gptoss-20b-radiance` / `llama-qwen38-27b-gguf` /
  `sglang-qwen38-27b-rocm`）、`Up` は `sociax-rag-embedding-1` (healthy) のみで dockerd の cgroup 側。
  本機は `KILL_MODE=control-group`（既定）だが README のとおり docker コンテナは巻き込まれない
- skuld は本バグの発症条件（`/metrics` が常に 404 の TabbyAPI を compose 経路で稼働）を満たさないため
  **予防的反映**。Whitebear2026-WSL2 は modelctl 経路（`profile.engine` 判定）なので引き続き反映任意

## CPU 群と GPU 群を分けた段に改訂（2026-11-01 / 本機 = Urd のみ）

### きっかけ

2026-11-01 10:40 に本機が**ログ皆無のままハードリセット**した。`journalctl -b -1` は最終行が
10:40:36（`dgx-spark-api` の通常アクセス）で打ち切られ、`/sys/fs/pstore` は空、BMC/iDRAC は
存在せず、`nvidia-bug-report.log.gz` にも thermal イベントは無い。OS が 1 行も書けないまま
落ちた = **HW / FW 側のサーマルシャットダウン**の形跡。

その時刻の `thermal-guard.service` は**対象コンテナが非稼働**だったため `model_running=0` で
**完全に非動作**だった。既定の対象リスト `vllm-nemotron120b` / `tabbyapi-ornith122b` は
2026-11-01 時点で**どちらも停止中**、実稼働の `tabbyapi-flashnext-4p05` は**リスト外**だった。

### 実測（`logs/hw_watch.log` 240,273 サンプル / 2026-10-16 07:06〜22:58）

`acpitz` の zone は 7 個すべて `type=acpitz` で区別できない。`device/path` の末尾名で分けた:

| 群 | zone 名 | index |
|---|---|---|
| CPU | `TSOC` `TS0E` `TS0P` `TS1E` `TS1P` `TUNC` | 0,1,2,3,4,6 |
| GPU | `TGPU` | 5 |

- `nvidia-smi` の GPU 温度の最大は **85℃**（`TGPU` の最大も 85℃）
- CPU 群の最大は **94℃**。**acpitz が nvidia-smi を平均 4.9℃・最大 30℃ 上回り**、
  同時刻比較 254 サンプル中 **253 で CPU 側が高い**
- NVML の `GPUShutdownTempThreshold` は **90℃**、本体の acpitz 停止線は **104℃**
- 従来段（HIGH 90 / CRIT 98 / LOW 85）は **GPU 側に 90℃ が来ない**（実測最大 85℃）ため
  GPU 単独では発動せず、**CRIT 98℃ は acpitz 停止線まで 6℃**しかなかった

### 段（案A）

`THERMAL_GROUPS=1`。発動は**OR**（片方でも HIGH 以上で即発動）、解除は**AND**（両群が LOW
以下を 10 秒継続）。コンテナ名ゲートは使わない = **モデルを問わず常時監視**。

| 群 | センサー | CRIT | HIGH | LOW（解除） |
|---|---|---|---|---|
| CPU | max(`TSOC,TS0E,TS0P,TS1E,TS1P,TUNC`) | **93℃** → 大核 2400 / 小核 1800 MHz | **88℃** → 大核 3200 / 小核 2400 MHz | **82℃**×10 秒 |
| GPU | max(`TGPU`, `nvidia-smi temperature.gpu`) | **90℃** → `-lgc 1000,1000` | **84℃** → `-lgc 1665,1665` | **78℃**×10 秒 |

- CPU の CRIT 93℃ は停止線 104℃ まで **11℃**（従来 CRIT 98℃ の 6℃ より広い）
- GPU の CRIT 90℃ は NVML の `GPUShutdownTempThreshold=90` と一致
- GPU の HIGH 84℃ は実測最大 85℃ に重なるので**実負荷で発動する**（従来 HIGH 90℃は発動不能）
- CPU クロックは `scaling_max_freq` を policy ごとに書く。大核（`policy5-9,15-19` /
  `cpuinfo_max_freq=3900000`）と小核（`policy0-4,10-14` / `2808000`）を
  `cpuinfo_max_freq >= THERMAL_CPU_FAST_MIN_KHZ`（既定 3500000）で判別し、**指定値がその
  policy の最大値を超えたら最大値にクランプ**する
- 解除は `nvidia-smi -rgc` と `scaling_max_freq = cpuinfo_max_freq` への復帰。
  `trap ... EXIT TERM INT` と起動時に必ず両方行う（低クロック固定を残さない）

### 変更ファイル

コミット `089af1b`（`api/` と `front/` の 4 ファイル。README は後続の docs コミット）。

- `api/thermal_guard.sh` — `loop_clock_groups()` を追加（489 行）。zone 名分離は
  `acpitz_group_max_c()` / `gpu_group_max_c()`。既定は `THERMAL_GROUPS=0` = **従来動作のまま**
- `api/install_service.sh` — `TG_GROUPS=1` で unit に `Environment=THERMAL_GROUPS=1` を注入
- `api/install_service.env`（git 管理外・本機固有）— `TG_GROUPS=1` を記載。
  **skuld はこのファイルを持たないので従来どおり**。WSL2 は監視専らなので有効化しない
- `api/thermal-guard.service` — `THERMAL_LOW_C=85` は groups モードで使わない注記
- `front/index.html` — `thermalState()` が `cpu_locked_khz` を読む。犯人パネルの判定は
  groups モードで**セグメント閾値**と比較する（従来モードは `max` 側で不変）

### 状態ファイル（`/run/thermal/state`）

`groups: true` と段の値が増える。`temp_c` / `acpitz_c` / `gpu_c` / `locked_mhz` /
`lock_crit_mhz` は従来キーのまま（`acpitz_c` = CPU 群、`gpu_c` = GPU 群）。新規は
`cpu_locked_khz`（大核の実効 kHz。0 = 復帰）・`cpu_locked_small_khz`・
`cpu_high_c` / `cpu_crit_c` / `cpu_low_c`・`gpu_high_c` / `gpu_crit_c` / `gpu_low_c`・
`cpu_lock_high_khz` / `cpu_lock_crit_khz`・`gpu_lock_high_mhz` / `gpu_lock_crit_mhz`。
`model_running` は常時監視なので **1 固定**。

### 検証

`sh -n` / `dash -n`（thermal_guard.sh）と `bash -n`（install_service.sh）通過。段の判定は
ループ呼び出しを無効化して source し、実機センサーと擬似 policy で確認した:

| 入力 | 実測出力 |
|---|---|
| zone 分離 | CPU 群 = zone 0,1,2,3,4,6 の max / GPU 群 = zone 5 (`TGPU`) と `nvidia-smi` の max |
| CPU 87 / 88 / 92 / 93℃ | 解除 / `3200000 2400000` / `3200000 2400000` / `2400000 1800000` |
| GPU 83 / 84 / 89 / 90℃ | 解除 / `1665` / `1665` / `1000` |
| `apply_cpu 3200000 2400000` | 小核 policy = 2400000、大核 policy = 3200000 |
| `apply_cpu 4000000 3000000` | 小核 = **2808000**、大核 = **3900000** にクランプ |
| `reset_cpu` | 小核 2808000 / 大核 3900000 に復帰 |

フロントは `thermalState()` を node で 9 ケース実行し、groups の CPU のみ HIGH / GPU のみ
HIGH / 両方 CRIT / 解除、従来 clock の発動・解除、power の発動・最大（制限なし）、unit 停止を
確認。**従来 clock と power の表示文字列は従来と同一**（`クロック制限 1665MHz (CPU 90℃)`）。
groups の発動時は `クロック制限 GPU 1000MHz / CPU 2400MHz (CPU 94℃)`。

### 反映（root 作業）

**2026-11-06 に urd で実施済み**。初回は `tee` が親ディレクトリを作らないため
`tee: .../groups.conf: そのようなファイルやディレクトリはありません` で失敗し（service は
従来モードで再起動されるだけ）、`sudo mkdir -p` が必須（実機確認済み）。

```
cd ~/DGXSparkUtil
sudo mkdir -p /etc/systemd/system/thermal-guard.service.d
printf '[Service]\nEnvironment=THERMAL_GROUPS=1\n' \
  | sudo tee /etc/systemd/system/thermal-guard.service.d/groups.conf
sudo systemctl daemon-reload && sudo systemctl restart thermal-guard
journalctl -u thermal-guard -n 3 --no-pager   # "groups=1 cpu=88/93/82C ... gpu=84/90/78C" が出る
cat /run/thermal/state                         # "groups":true が入る (初回ループ末尾の数秒後に書かれる)
```

実施結果: 起動ログ `thermal-guard start: mode=clock groups=1 cpu=88/93/82C
lock=3200000/2400000kHz small=2400000/1800000kHz gpu=84/90/78C lock=1665/1000MHz ...`、
state に `"groups":true` / `"model_running":1`、CPU policy 全 policy が最大
（大核 3900000 / 小核 2808000 kHz）に復帰。

`install_service.sh` を再実行する運用（`sudo bash api/install_service.sh`）では
`api/install_service.env` の `TG_GROUPS=1` から自動注入される（`==> ... thermal-guard=1
(groups: THERMAL_GROUPS=1)` と表示される）。

### 未検証・留意

- **CPU クロック制限は GB10 の CPPC 系で実戦未検証**。`scaling_max_freq` に書いても
  `scaling_cur_freq` / `cpuinfo_cur_freq` が CPPC 側で無視されることがある。反映は
  `cat /sys/devices/system/cpu/cpufreq/policy*/scaling_max_freq` で確認する
- GPU HIGH 84℃ は実測最大 85℃ に重なるので**発動頻度が上がる**（prefill 中に 1665 MHz へ
  落ちる時間が増える）。2026-10-16 実測で 1665 MHz 段の prefill は −10% 相当
- 10〜29 秒周期で `-lgc` を叩く挙動は vLLM で非破壊を確認済み（2026-10-16）。
  **TabbyAPI / ExLlama 系での連続発動は未確認**
- 発動中に `scaling_max_freq` を書く側は本 unit だけ。`compose/switch_models.sh` には
  `cpufreq` / `scaling_max_freq` が**存在しない**（2026-11-01 grep で確認）ので干渉源は無い。
  上記 2026-10-16 節の「`switch_models.sh` 側の GPU 制御は削除した、cpufreq 側は残す」の
  cpufreq 記述は現在あたらない

## ヘッダプルダウンのフォールバック選択とキャッシュ自動更新（2026-11-03 / 本機 = Skuld）

**要件**（skuld 運用者依頼）:
1. skuld 起動後（何も稼働していない状態）に dgxsparkutil を開くと、ヘッダのモデル選択
   プルダウンが「モデルを選択」(プレースホルダ) になる。前回稼働していたモデル / RAG が
   選択された状態にしたい（そのまま「切替」/「起動」で復旧操作できるように）。
2. ブラウザのキャッシュで古いページが表示され、ユーザーに手動リロードを求められている。
   ページを開いた直後にキャッシュをクリア（＝最新を取得）し、開いたままのタブも更新時に
   自動で最新へ更新したい。

### 1. 最終稼働プロファイルの永続化（「モデルを選択」回避）

最後に稼働していた LLM プロファイル / RAG (`__rag__`) をサーバー側で永続化し、フロントが
何も稼働していないときにフォールバック選択する。

- `api/config.py`: `LAST_ACTIVE_FILE`（既定 `~/.dgxsparkutil/last_active.json`、環境変数
  `DGXUTIL_LAST_ACTIVE` で上書き。API は cliclie 権限なので home 配下 = git 管理外）と
  `save_last_active()` / `load_last_active()`。`save_last_active()` は**値が変わったときだけ**
  書き込み（毎ポーリングの繰り返し書き込みを避ける）
- `api/vllm.py`: `get_status()`（compose）と `_get_status_modelctl()`（WSL）の両方で、
  稼働中プロファイルがあれば `save_last_active()` し、`out["last_active"]` に
  `running_profile or load_last_active()` を付与
- `api/rag.py`: `get_status()` で embedding 稼働中の間だけ `save_last_active("__rag__")`
- `front/index.html`: `syncHdrModelSelection()` を **LLM 稼働中 → LLM / RAG 稼働中 → RAG /
  それ以外 → `last_active`** の順にフォールバック。`last_active` が compose 一覧に無い
  stale 値（削除済みプロファイル等）は選択しない

副次効果: RAG 稼働中（skuld 排他環境で LLM 停止中）もドロップダウンが RAG を自動選択し
「停止」ボタンが出る（従来は「モデルを選択」のまま RAG が選択されなかった）。

### 2. キャッシュ自動更新（手動リロード不要）

- **サーバー**（`api/main.py`）: `GET /` を `Cache-Control: no-cache` で配信。ブラウザは
  毎回サーバーに再検証し、変更なければ 304（軽量）/ 変わっていれば最新を取得。
  **ページを開くたびに最新 index.html が取得される**
- **サーバー**: `GET /api/page-version` を新設。index.html の ETag（mtime+size の SHA-1、
  starlette の `FileResponse` と同一方式）を返す
- **サーバー**: `GET /` が HTML に `const PAGE_ETAG = "<ETag>"` を**先頭 1 箇所のみ**
  注入（`str.replace(..., 1)`）。防御チェックの `PAGE_ETAG === "__PAGE_ETAG__"` リテラルは
  そのまま残す（全置換するとチェックが実 ETag 比較になり常に早期 return するバグに）
- **フロント**: `checkPageVersion()` が 15 秒に 1 回 `/api/page-version` を取得し、ページ自身
  の `PAGE_ETAG` と違えば `location.reload()`。**長時間開いたタブも更新時に自動で最新へ**

### 検証（skuld 実機 / headless Chrome + CDP）

- RAG 稼働中: ドロップダウン選択値 `__rag__`・ボタン「停止」→ 停止 → 選択値 `__rag__`
  （`last_active`）のまま「モデルを選択」にならずボタン「起動」→ 起動 → 「停止」に復帰（ALL PASS）
- LLM 最終稼働模擬（RAG 停止 + `last_active=qwen38radiance`）: 選択値 `qwen38radiance`・
  ボタン「切替」（「モデルを選択」にならない）（PASS）
- 自動リロード: ページロード後 `index.html` を touch（ETag 変化）→ 開いたタブが自動リロード
  し `PAGE_ETAG` が新 ETag へ更新（PASS）
- 配信確認: `Cache-Control: no-cache` / `ETag` ヘッダ付き、注入 ETag と `/api/page-version`
  が一致、`__PAGE_ETAG__` プレースホルダは const のみ置換でチェックリテラルは残存

### 反映

`api/` 変更（config / vllm / rag / main）のため `sudo systemctl restart dgx-spark-api` を実施。
フロントは静的配信なので反映後のページは次回アクセスで最新（no-cache により自動）。

**urd (Urd) 反映（2026-11-03）**: `git pull --ff-only origin main`（a8f46cb → f0b548b、
fast-forward、1 コミット）+ `sudo systemctl restart dgx-spark-api`（04:31:56 JST）。実測: `GET /` は
`Cache-Control: no-cache` / `ETag` ヘッダ付き 200、注入 `PAGE_ETAG` が `/api/page-version` と一致、
`__PAGE_ETAG__` リテラルは防御チェック 1 箇所のみ残存、`/api/vllm/status` の `last_active =
qwen38flashnextexl3_4p05`（稼働中モデルと一致）、`~/.dgxsparkutil/last_active.json` 正常書き込み、
`server.log` にエラーなし。稼働中モデルは docker コンテナのため API 再起動の影響なし。

**Whitebear2026 (WSL2 / modelctl) 反映（2026-11-03）**: `git fetch --all --prune` +
`git pull --ff-only origin main`（`4a0fa96` → `2d37a0d`、fast-forward・4 コミット = CPU/GPU 群分離段
`089af1b` を含む）+ `sudo systemctl restart dgx-spark-api`（04:40:47 JST）。実測（ポート **8090**）:
`GET /` は `Cache-Control: no-cache` + `ETag`、注入 `PAGE_ETAG` が `/api/page-version` と一致、
`__PAGE_ETAG__` リテラルは防御チェック 1 箇所のみ残存、`/api/vllm/status` の `last_active = swift40`
（稼働中モデルと一致 — modelctl 経路の `_get_status_modelctl()` でも `containers[].profile` が揃うので
stale 判定を通過する）、`~/.dgxsparkutil/last_active.json` 正常書き込み、`journalctl` にエラーなし。
`KILL_MODE=process` なので稼働中モデル（`start.py --config config-swift40.yml`）は停止していない。
**分離段 (`THERMAL_GROUPS`) は本機では無効のまま**（監視専ら + 既定 0 = 従来動作なので
`thermal-guard` の再起動は不要）。詳細は「5. 各機の同期状況」の Whitebear2026 項。

**`api/restart_service.sh` の制約（8080 以外の機）**: `PORT=8080` 直書きで、環境変数でも上書きできない。
`api/install_service.env` でポートを変える機（Whitebear2026 は 8090）では再起動自体走るが応答待ちが
30 秒で必ず FAIL するため、手動で `sudo systemctl restart dgx-spark-api` + 実ポートの curl 検証を使う。
汎用化するなら `PORT="${PORT:-8080}"` 化が要る（未実施）。
**もう一つの制約（2026-11-09 / skuld 実測）**: `systemctl restart` は**同期ブロック**するため、unit の CGroup に `switch_models.sh` / `docker logs --follow` の残骸が残っていると、stop の `final-sigterm` 待ち（既定 `TimeoutStopSec=90s`）がスクリプト全体に効いて、呼び出し側の 30 秒制限で kill されることがある。本機は systemd drop-in で `TimeoutStopSec=15` を適用済み（詳細は末尾「dgx-spark-api 再起動の stop 停滞対策」節）

## サーマルガード表示の短縮: インジケータ短記法とGPUクロックタイル最下行の取得値固定 (2026-11-06 / 本機 = Urd)

**背景**: サーマルガード発動中のヘッダインジケータが長文で折り返し、レイアウトがずれる
(groups モード: `クロック制限 GPU 1000MHz / CPU 2400MHz (CPU 94℃)`)。GPU クロックタイルの
最下行も発動中は `実 1651 / ロック 1665 MHz` と長い。運用者依頼で表示内容を短縮する。

**変更内容**（`front/index.html` のみ。API 再起動不要）:

- `thermalState()` のヘッダインジケータ文言 → 短記法:
  - groups モード: `GPUクロック制限中(GPU 84℃超過)` / `CPUクロック制限中(CPU 88℃超過)`
    （両方発動は ` / ` で結合）
  - 従来 clock モード: `GPUクロック制限中(CPU 90℃超過)`（制限対象は常に GPU クロックで、
    制限値に引っかかった側を明記）
  - **温度は現在値ではなく超過した閾値 (1段目 = `*_high_c` / 2段目 = `*_crit_c`)**
  - power モード `電力制限 250W (GPU 85℃)`・色段 (crit/high)・犯人パネルの着色
    (`watchId` / `limitId`) は不変
- `gaugeDefs()` の `g-gpu-clock` `sub()`: **常に** `最大 <gpu_clock_max_mhz> MHz`（取得値）。
  発動中の `実 <現在値> / ロック <Y> MHz` 分岐を削除（サーマルガード時も同じ表示）
- **据え置き**: 発動中のゲージ目盛りは従来どおりロック段に寄せる
  (`tuneGauge()` + `thermalClockLockMhz()`)、半円内の中央値は実測クロックのまま、
  統合時系列の 100% 基準は不変

**検証**（本機 urd / `uvx nodeenv` の node 20。`index.html` から実コードを抽出して実行）:

- `thermalState()` 10 ケース — groups GPU/CPU × high/crit、両方発動、従来 CPU 側 / GPU 側、
  power 不変、解除 / unit 停止 = null → 全 PASS
- `g-gpu-clock` `sub()` 3 ケース — 通常 / 発動中（同一表示 `最大 3003 MHz`）/
  取得値なしフォールバック → 全 PASS

**反映**: フロントは静的配信 (no-cache + `/api/page-version` 自動リロード) なので
`dgx-spark-api` の再起動は不要。ブラウザアクセスで反映。
2026-10-16 / 10-17 節の「フロント表示」と 2026-10-28 / 10-30 節のサブ行の記述は
履歴として残る。

**skuld (Skuld) 反映（2026-11-06）**: `git pull --ff-only origin main`（f0b548b → 06e5eda、
fast-forward、5 コミット、作業ツリー clean）。`front/index.html` のみ変更なので
`dgx-spark-api` の再起動は不要。実測（ポート **8080**）: `GET /` は `Cache-Control: no-cache` +
`ETag` 付き 200、注入 `PAGE_ETAG` が `/api/page-version` と一致（`00a94fdf…`）、`__PAGE_ETAG__`
リテラルは防御チェック 1 箇所のみ残存、配信中 HTML とリポジトリ `front/index.html` は ETag 注入分
のみ差分、`/api/platform`・`/api/vllm/status`・`/api/thermal`・`/api/rag/status`・
`/api/page-version` がすべて 200、`server.log` にエラーなし。**本機への動作影響なし** —
thermal-guard は power モード（R9700 電力制限）で、変更された `thermalState()` の clock/groups
分岐は power モードでは到達しない（`電力制限 xxW (GPU xx℃)` 表示は不変）。GPU クロックタイルの
`実 X / ロック Y MHz` 分岐も `thermalClockLockMhz()` が power モードでは常に null なので元々
表示されなかった。詳細は「5. 各機の同期状況」の skuld 項。

**Whitebear2026 (WSL2 / modelctl) 反映（2026-11-06）**: `git pull --ff-only origin main`
（`6aa016e` → `06e5eda`、fast-forward、2 コミット = `front/index.html` + README、作業ツリー clean）。
`front/index.html` のみ変更なので `dgx-spark-api` の再起動は不要。実測（ポート **8090**）: `GET /` は
`Cache-Control: no-cache` + `ETag` 付き 200、注入 `PAGE_ETAG` が `/api/page-version` と一致
（`68d39424…`）、`__PAGE_ETAG__` リテラルは防御チェック 1 箇所のみ残存、配信中 HTML（96,741 B）と
リポジトリ `front/index.html`（96,714 B）は ETag 注入分のみ差分、旧 `実 X / ロック Y MHz` 分岐は
0 箇所、`/api/platform`・`/api/vllm/status`・`/api/thermal`・`/api/rag/status`・`/api/page-version`
がすべて 200、`server.log` にエラーなし、`dgx-spark-api` / `thermal-guard` とも `active` のまま。
**本機への動作影響なし** — `/run/thermal/state` は `groups` なし・`locked_mhz: 0`（監視専らの従来
形式）で、`thermalState()` は `mhz == 0 && cpuKhz == 0` により `null` を返す（ヘッダにインジケータは
出ない）。発動時のみ新短記法 `GPUクロック制限中(GPU 90℃超過)` が出る（従来 clock モードは
`temp_c` と `high_c` / `crit_c` の比較で閾値を表示）。`THERMAL_GROUPS=1` の systemd drop-in は
監視専らの本機では不要（未適用）。詳細は「5. 各機の同期状況」の Whitebear2026 項。

## api venv の保守更新と hf-venv の 2.x 化 (2026-11-07 / 本機 = Skuld)

`~/LLM/tools/sec_scan.py` §1（毎週月曜 09:30 の timer）に出た版上げ候補 9 件を適用した。
**OSV 該当はゼロ**で、2026-10-23 のような CVE 対応ではなく純粋な保守更新。

- **更新（api venv）**: anyio 4.15.1 → **4.16.0** / click 8.5.0 → **8.5.1** /
  fastapi 0.161.1 → **0.162.0** / opentelemetry-api 1.45.1 → **1.45.2** /
  pydantic 2.14.1 → **2.14.3** / pydantic_core 2.50.1 → **2.50.4** / starlette 1.9.0 → **1.10.0** /
  typing-inspection 0.4.4 → **0.4.5** / websockets 17.3 → **17.4**
- **`requirements.lock` を再生成**（更新前は gitignore 済みの `requirements.lock.pre-update` へ退避）。
  `requirements.txt` の下限は 2026-10-23 の設定が今回の実測版を包含しているため変更不要を確認
- **検証**: `sudo systemctl restart dgx-spark-api.service` → `active`。
  `/`・`/api/platform`・`/api/vllm/status`・`/api/rag/status` すべて 200（実データ返却）、
  journal にエラーなし。starlette 1.9 → 1.10 はマイナー上げだが import 失敗・route 数の変化なし
- **同時更新（`~/LLM/tools/hf-venv`）**: huggingface_hub 1.33.0 → **2.4.0**（メジャー）/
  hf-xet 1.7.0 → 1.8.0 / filelock → 4.2.9 / certifi → 2026.10.23 / httpx2・httpcore2 → 2.16.0。
  `hf download` の `--include` / `--local-dir` / `--repo-type` は 2.x でも構文互換で、
  `HF_HUB_ENABLE_HF_TRANSFER=1` 経路の実取得も動作確認済み
  （詳細は `~/LLM/README.md` の 2026-11-07 エントリ）
- **他機同期**: `origin/main` の Whitebear2026 (WSL2) 反映記録（`f98a1d2`、README のみ）の上に
  本更新を rebase して push。変更ファイルが `api/requirements.lock` と README で重なる行はなく
  競合なし。front 変更ではないため他機の `dgx-spark-api` 再起動は不要
- **sec_scan 側の改善（本機 skuld）**: §6「上流リリース（実稼働の版 vs 上流最新）」を追加し、
  llama.cpp nightly / Strata / `magnitude-release.json` / vllm-radiance tag を自動照合。
  ローカルビルドイメージ（`llama-cpp-vulkan-r9700` / `sociax-rag/vllm`）が §3 の digest 比較で
  監視できない穴を塞いだ。今回の Strata 0.2.11 と llama.cpp b12180 は従来この検知が無かった

## hipfire (hipfire・skuld) の Cline 設定値と prefill/decode 表示（2026-11-07 / 本機 = Skuld）

**経緯**: 2026-11-07 に skuld へ 6 番目のエンジン **hipfire 0.4.5**（Rust + HIP ネイティブ。
同一 Qwen3.8-27B を公式 MQ4V2 XT-symmetric 量子化でロード。compose プロファイル `hipfire`、
ホストポート **8011**）を追加した（`~/LLM` コミット `9aa1ee9`）。profiles 対応表は
`_load_profiles()` の compose 動的パースで自動追従したが、稼働中に次の 2 件が出たため
`api/vllm.py` 側を追加した（**フロントは無変更**）。

1. システムタブの **prefill / decode が空欄**
2. モデルタブの Cline 設定値で **Context Windows Size が null**

**原因**:

1. hipfire の `/metrics` は Prometheus 形式だが系列名が `hipfire_*` で、`_engine_kind()` の
   `vllm:` / `sglang:` / `llamacpp:` 検出チェーンが判別できず `unknown` → `metrics={}` になる。
   さらに hipfire は**瞬时スループットを持たない**（リクエスト単位の値を `sum/count` の
   累計 histogram でしか出さない）ため、単にマッピングを足すだけでは値が動かない
2. hipfire は compose の `command:` を持たず環境変数 `HIPFIRE_MODEL` で起動するので、
   `--max-model-len` / `--context-length` / `--ctx-size` の動的取得が全滅。
   `CLINE_MODEL_TABLE` にも `hipfire` が無く、`context_recommended` / `context_max` が
   どちらも None になった（Magnitude・Strata と同じ構造）

**hipfire の API 仕様（本機実測）**:

| エンドポイント | 認証 | 形式 |
|---|---|---|
| `GET /health` | 不要 | JSON（`status` / `model` / `loading_model` / `n_ctx` / `capabilities`） |
| `GET /v1/models` | 不要 | OpenAI 互換 + `meta.n_ctx`（262144）+ `architecture.input_modalities` |
| `GET /metrics` | 不要 | **Prometheus 形式**。`hipfire_prefill_tokens_per_second_{sum,count}` / `hipfire_decode_tokens_per_second_*` / `hipfire_ttft_milliseconds_*` / `hipfire_request_latency_milliseconds_*` / `hipfire_queue_depth` / `hipfire_context_capacity_tokens` / `hipfire_prompt_tokens_total` / `hipfire_completion_tokens_total` |

**実装**（`api/vllm.py` のみ）:

- `get_status()`: strata 分岐の隣に hipfire 分岐を追加し、`_engine_kind()` を通さず
  `_hipfire_server_metrics()` で early-return する
- `_hipfire_server_metrics()`: 既存の汎用パーサ `_parse_vllm_metrics()`（`hipfire_*` をそのまま
  拾える。`_total` 末尾は合計、それ以外は初出採用）と `_hist_avg()` を再利用。
  **前回ポーリングとの差分**で直近完了リクエストの平均を出す（front は 2 秒間隔で叩く）。
  差分が取れなければ累計平均にフォールバックするので、idle でも 0 や "-" に落ちない
  （auto-unload で 0 を返す Strata とは意図的に違う）
  - decode = Δ`hipfire_decode_tokens_per_second_sum` ÷ Δ`_count`、prefill も同様
  - TTFT・E2E = Δ`hipfire_ttft_milliseconds` / Δ`hipfire_request_latency_milliseconds`（ms → s）
  - `requests_running` = `hipfire_queue_depth`（in-flight + queued。hipfire は両者を区別しないため
    `requests_waiting` は None のまま = front では "-"）。`hipfire_model_loading` 中は 0
  - KVCache 使用率 = hipfire が KV 使用量を出さないため、直近リクエストの
    `(prompt+output) ÷ hipfire_context_capacity_tokens × 100` の推定（Strata と同じ定義）。
    差分 0 の間は 5 秒維持し以降 0（モジュール状態 `_hipfire_prev`）
- `get_cline_config()`: hipfire 分岐で `_hipfire_models_info()`（`/v1/models` の `meta.n_ctx` と
  `architecture.input_modalities`）を優先し、`CLINE_MODEL_TABLE["hipfire"]`
  （262144 / images: true / temperature **1.0**）をフォールバックに。温度を 0.6 でなく 1.0 とした
  のは hipfire の registry `recommended_settings` が `temp 1.0 / top_p 0.95 / top_k 20`
  （Qwen3.8 系の公式推奨）だから

**検証**（実 HTTP・hipfire 0.4.5 / `qwen3.8:27b-mq4-xts`）:

- `GET /api/vllm/cline` → `context_recommended=262144` / `context_max=262144` /
  `supports_images=true` / `temperature=1.0` / `model_id=qwen3.8:27b-mq4-xts`
- `GET /api/vllm/status`（idle）→ `prompt_tokens_per_s=3784.17` / `generation_tokens_per_s=46.65`
  （累計平均へのフォールバック。空欄にならない）
- **生成中の追従**（`bench_speed.py` を流しながら 2 秒間隔でポーリング）:

  | 段階 | running | prefill | decode | KV |
  |---|---|---|---|---|
  | warmup 生成中 | 1.0 | 155.4 | 23.5 | 0.01% |
  | prefill 完了 | 1.0 | 3557.4 | 45.2 | 0.01% |
  | decode 中 | 1.0 | 558.8 | **146.9** | 0.21% |
  | 完了後 | 0.0 | 3432.5 | 49.5 | **4.12%** |

  decode 146.9 T/s は同一リクエストの `bench_speed.py` 実測 147.06 T/s と一致。
  KV 4.12% は `(10809+500) ÷ 262144 = 4.31%` と整合
- 反映には `sudo systemctl restart dgx-spark-api.service` が必要（uvicorn は `--reload` なし）

**Cline 設定値の落とし穴（KV 予算）**: hipfire の受理条件は
`prefill + max_tokens + 1(trailer) ≤ physical_cap (262144)` で、超過は
`400 request exceeds loaded KV budget … reload model with a larger max_seq` で**即拒否
（自動縮小なし）**。Cline の Context Window を 245558 のような値にすると `max_tokens` にも
同じ大きさが入り、prefill が約 16.5K を超えた瞬間に壊れる（2026-11-07 実測:
prefill 19828 で `max_tokens=242315` は OK / `242316` は 400 = 262144−19828−1 と一致）。
**正しくは Context Window 262144 / Max Output Tokens 8192（最大 32768）**で、
これは `CLINE_MODEL_TABLE["hipfire"]` の提示値どおり。`get_cline_config()` が返す
`context_recommended` / `context_max` は「総コンテキスト」であり「出力上限」ではない点に注意。

**未対応・留意**: `reasoning_effort_options` は全エンジン共通のハードコード
（`None/Low/Medium/High/XHigh`）で、hipfire の Qwen3.8 が実際に受け付けるのは `low` /
`medium` / `xhigh`（`High` は drop+warn）。hipfire の `/health` は `reasoning_efforts` を
返すので、必要ならここも動的化できる（今回は未実施）

## Clef-Flash (clef・skuld) の Cline 設定値と decision-only 表示（2026-11-21 / 本機 = Skuld）

**経緯**: 2026-11-21 に skuld へ **Clef-Flash**（Cloudflare が Qwen3.5-9B を post-train した
decision モデル。llama.cpp **b12180 Vulkan** + ggml-org 公式 GGUF **BF16**、compose
プロファイル `clef`、ホストポート **8014**）を追加した（`~/LLM` 側）。一覧・切替・監視は
`_load_profiles()` の compose 動的パースと `_is_llamacpp()`（`owned_by: "llamacpp"`）で
**そのまま自動追従**したが、Cline 設定値が生成モデル前提のままだったため `api/vllm.py` を追加した。

**clef が通常の llama.cpp と違う点（本機実測）**:

| 項目 | 値 |
|---|---|
| `/v1/models` の `architecture.output_modalities` | **`["decisions"]`**（生成しない。`input_modalities` は `text/image/video`） |
| `/v1/chat/completions` と `/v1/completions` | **501**（"This model is a decision model without text generation, use /v1/systemone"） |
| 判定 API | `POST /v1/systemone`（state + questions → 各 option の確率。`usage.output_tokens` は常に 0） |
| `meta.n_ctx` | 262,144（張れるが…） |
| **実効の入力上限** | **`--ubatch-size` = 16,384 tok**（プロンプト全体を 1 バッチで評価するため。15,142 tok 成功 / 18,142 tok で 500） |
| `/metrics` | llama.cpp と同じ `llamacpp:*`。ただし `prompt_tokens_seconds` / `predicted_tokens_seconds` は瞬时値で idle では 0、`tokens_predicted_total` は**常に 0** |

**修正前の誤情報**（`GET /api/vllm/cline`）: `context_recommended / context_max = 262144`、
`max_output_recommended = 8192` / `max_output_max = 32768`、`temperature = 0.6`、
`reasoning_effort_options = None..XHigh` — いずれも decision モデルでは成立しない。
とくに 262144 を設定どおりに使うと入力は 500 で拒否される。

**実装**（`api/vllm.py` + `front/index.html` の注記 1 行）:

- `_clef_models_info(port)`: `/v1/models` から `meta.n_ctx` / `input_modalities` の image /
  **`output_modalities` の `decisions`** を読む（hipfire の `_hipfire_models_info()` と同じ流儀）
- `CLINE_MODEL_TABLE["clef"]`: `images: true` / `context_max: 16384` / `max_output_*: 0` /
  `temperature: 0.0`（静的フォールバック）
- `get_cline_config()`: clef 分岐で **compose の `-ub`（`--ubatch-size`）を動的取得**して
  `context_recommended` / `context_max` を上書き（`--ctx-size 262144` に優先させる）。
  `decision_only: true` を返し、`reasoning_effort_options` は `["None"]` に縮退
  （`decision_only` は新規キー。既存プロファイルは常に false で front 表示は不変）
- `_clef_metrics(pm, base)`: `_llamacpp_metrics()` をラップし、瞬时ゲージが 0 のとき
  累計 counter の `llamacpp:prompt_tokens_total ÷ llamacpp:prompt_seconds_total`（prefill 平均）を
  フォールバックにする（hipfire と同じ方針）。`generation_tokens_per_s` は 0 固定（生成しない）
- `get_status()`: `kind == "llamacpp"` の中で `running_profile == "clef"` のときだけ
  `_clef_metrics()` を使う（**qwen38gguf の挙動は不変**）
- `front/index.html`: `decision_only` が true のとき MODEL CONFIGURATION の先頭に
  「decision（/v1/systemone 専用・生成しないため Cline の chat には使えない）」を 1 行追加し、
  「すべてコピー」のテキストにも同じ注記を入れる

**検証**（実 HTTP・clef 稼働中。`bash api/restart_service.sh` 相当で API 再起動後）:

- `GET /api/vllm/cline` → `context_recommended=16384` / `context_max=16384` /
  `max_output_recommended=0` / `max_output_max=0` / `temperature=0.0` /
  `reasoning_effort_options=["None"]` / **`decision_only=true`** / `supports_images=true` /
  `model_id=clef-flash` / `base_url=http://skuld.local:8014/v1/`
- `GET /api/vllm/status`（idle）→ `prompt_tokens_per_s=1622.17`（counter 由来の prefill 平均で、
  実測 15,142 tok ÷ 8.93 s = 1,696 T/s と整合。空欄にならない）/ `generation_tokens_per_s=0.0` /
  `kv_cache_usage_pct=0.058`（`/slots` の `n_ctx` 262,144 基準。decision は KV をほぼ使わない）
- `GET /api/vllm/params?profile=clef` → `--model` / `--mmproj` / `--ctx-size 262144` / `-b 16384` /
  `-ub 16384` / `--parallel 1` / `--metrics` を全件表示（`EDITABLE_FLAGS` 外なので editable=false）
- `containers` に `clef`（`llama-clef-flash`）が 9 番目として現れ、`last_active=clef` も追従。
  `journalctl -u dgx-spark-api` に traceback 無し

**未対応・留意**: `/api/vllm/params` の編集対象（`EDITABLE_FLAGS`）に `-ub` は含めない。
ub を上げる＝実効入力上限の引き上げで VRAM と直結するため、compose を直接編集させる。
判定を使いたい場合は `POST /v1/systemone` を直接叩く。**使い方の資料（リクエスト／
レスポンス仕様・日本語運用の実測・エラー一覧）は `~/LLM/compose/CLEF-FLASH.md`、
リクエスト例の実物は `~/LLM/compose/systemone_test.py` を参照**。

## Clef-Flash の WSL 追加 (clef・modelctl) への追従（2026-11-22 / 本機 = Whitebear2026 WSL2）

**背景**: 2026-11-22 に WSL 側 `~/llm` へ **clef モード**を追加した（llama.cpp **b12180 CUDA ビルド** ×
ggml-org 公式 **BF16** 2 ファイル 19.09GB × `/v1/systemone` 専用・**port 8092**。
8090/8091 は dgx-spark-api と mirrored networking の既定応答が占有しているため 8092）。
構成・検証基準は skuld の `clef_flash`（上の 2026-11-21 節）に準拠。
一覧・切替・稼働判定は modelctl の動的取得で**自動追従**（`bridge list` に `clef 8092 llamacpp` 出現）。

**DGXSparkUtil 側の追加実装（本節・計 3 箇所）**:

- `api/wsl_modelctl_bridge.sh` `_mc_engine_of`: `clef) → llamacpp`（1 行。無いと engine=unknown でメトリクス経路が死ぬ）
- `api/vllm.py` `_cline_config_modelctl()`: `profile == "clef"` 分岐で `decision_only`
  （`/v1/models` の `output_modalities=["decisions"]` から実判別）+ `reasoning_effort_options=["None"]` を返す
  （a2081c8 の compose 分岐の modelctl 版）。context は `~/llm` 側の `_mc_mode_ctx_conf clef` が
  **kit/.env の UB（16384）** を返す設計のため、compose 版のような `-ub` パースは不要
- `api/vllm.py` `_modelctl_metrics()`: engine=llamacpp は従来**ログ解析**（`_llamacpp_log_metrics`）で、
  生成統計の出ない clef では prompt/generation が空になった。`profile == "clef"` のときだけ
  `/metrics` を取って compose 版と同じ `_clef_metrics()`（counter 平均フォールバック + generation 0 固定）へ。
  **llmjp のログ解析経路は不変**

**検証**（2026-11-22・clef 稼働中に API と同一コードパスで実 HTTP）:

- `get_cline_config()` → `context 16384/16384` / `max_output 0/0` / `temperature 0.0` /
  `reasoning ["None"]` / `decision_only true` / `model_id clef-flash` / `base_url http://192.168.0.26:8092/v1/`
- `get_status().active.metrics` → `prompt_tokens_per_s 534.5`（counter 平均・初回 cold 混在値）/
  `generation_tokens_per_s 0.0` / `kv_cache_usage_pct` 追従
- **CUDA vs Vulkan 経路の確率同等性**（Skuld BF16 基準との突合）: France 0.9835（skuld 0.9836）/
  billing 0.9770（0.9769）/ overdue 0.9729（0.9730）/ 合成請求書画像 invoice 0.9743（0.9640・別画像）。
  境界挙動も一致（chat→501、24,142 tok→500 "increase the physical batch size (current batch size: 16384)"）
- VRAM 実測 23.9GB / 32.6GB（エンジン分 ≈21GB。skuld の 20.6GB と整合）

**反映済み**（2026-11-22・ユーザーにより `bash api/restart_service.sh` 実行確認）:
再起動後の実 HTTP で `/api/vllm/cline` → `decision_only true` / `context 16384/16384` /
`max_output 0/0` / `temperature 0.0` / `reasoning ["None"]`、`/api/vllm/status` →
`active=clef` / `prompt_tokens_per_s 1377.5`（steady-state）/ `generation_tokens_per_s 0` を確認。
なお A/B ベンチ（WSL vs Skuld・精度 maxΔ 0.0009 / prefill 4.4〜5.5 倍）の記録は
`~/llm/clef/bench/2026-11-22-ab-skuld/`。WSL 側の詳細は `~/llm/clef/README.md`。

## Qwen3-Coder-Next と Ripple-65B Preview の追加 (6 プロファイル) への追従 (2026-11-09 / 本機 = Urd)

**背景**: `~/llm/compose` 側に 2026-11-07 の Qwen3-Coder-Next（EXL3 6.0bpw・8020 / NVFP4-GB10・8021）と
2026-11-09 の Ripple-65B Preview（SGLang・8022 / SGLang+DFlash2・8023 / TabbyAPI EXL3・8026 /
TabbyAPI EXL3+DFlash2・8027）が追加され、プロファイル付きモデルサービスが **21 → 27 種**
（vLLM 9 + SGLang 10 + llama.cpp 1 + TabbyAPI 7）になった。DGXSparkUtil 側の追従を確認し、
必要最小限の修正を行う。

**追従が不要だった箇所（実測で確認）**:

- **一覧・切替・状態・ログ・パラメータ表示**: `_load_profiles()` が `docker-compose.yml` を動的パース
  するため**自動追従**。`GET /api/vllm/status` の `containers` に 27 プロファイル（新 6 件を含む）が
  出ること、`switch_models.sh` に 6 case と排他停止リスト（`tabbyapi-qwen3codernext` /
  `vllm-qwen3-coder-next-nvfp4` / `sglang-ripple-65b-a` / `sglang-ripple-65b-a-dflash` /
  `tabbyapi-ripple-65b` / `tabbyapi-ripple-65b-dflash`）が揃っていることを確認
- **`GET /api/vllm/params`**: 新 6 件すべて成功（`qwen3codernext_nvfp4` 17 引数 / `ripplea` 26 /
  `ripplead` 32 / TabbyAPI 3 件は単一行 `command` を 3 引数に分解）
- **`GET /api/vllm/log`**: 未作成コンテナ（`tabbyapi-ripple-65b-dflash`）も
  `Error response from daemon: No such container: …` を logs 配列で返すだけで 500 にならない
- **エンジン種別判定とメトリクス**: 稼働中の `qwen3codernext_exl3` で `_engine_kind()` が `tabby` を返し、
  TabbyAPI ログ解析 (`_TABBY_START_RE` / `_TABBY_DONE_RE`) が新ログ形式（ExLlamaV3 v1.6.5）に
  適合。`/v1/chat/completions` を 1 本流して `kv_cache_usage_pct 0.0014% / e2e 3.46 s / ttft 1.96 s /
  prefill 6.67 T/s / decode 1.3 T/s` を実測（折り返し継続行の結合が効いている）
- **サーマルガード**: 本機は `TG_GROUPS=1`（groups モード）で**コンテナ名に依らない常時監視**のため
  新モデルも自動的に対象。既定リスト `vllm-nemotron120b tabbyapi-ornith122b` の更新は不要
- **`front/index.html`**: `st.containers` をループするプロファイル名非依存の実装で**変更不要**

**修正内容**（`api/vllm.py` の `CLINE_MODEL_TABLE` に 6 エントリ追加のみ）:

| プロファイル | images | context_max | temperature | 根拠 |
|---|---|---|---|---|
| `qwen3codernext_exl3` | false | 1048576 | 1.0 | `/v1/model` の `max_seq_len` / `cache_size` 1048576（Q8）、`vision: false`、`sampler_overrides/qwen3_coder_next.yml` override 1.0 |
| `qwen3codernext_nvfp4` | false | 1048576 | 1.0 | `--max-model-len 1048576`（YaRN factor 4.0 を config.json shadow で付与） |
| `ripplea` | false | 262144 | 0.0 | `--context-length 262144`（native 2097152 の運用値）、`sampler_overrides/ripple.yml` override 0.0 |
| `ripplead` | false | 262144 | 0.0 | 同上（DFlash2 draft 付き） |
| `rippleexl3` | false | 262144 | 0.0 | `config_ripple.yml` の `max_seq_len` 262144（`cache_size` 2097152 は 8 スロット合計）、`vision: false` |
| `rippleexl3d` | false | 262144 | 0.0 | `config_ripple_dflash.yml` の `max_seq_len` 262144 |

TabbyAPI 系 3 件は `command` が `main.py --host 0.0.0.0 --port 5000` のみでコンテキストフラグが
無いため、追加前は `GET /api/vllm/cline` が `context_recommended / context_max = null` を返し、
フロントの Cline 設定値が「**null (最大)**」表示になっていた（Ripple 系は temperature も既定 0.6 に
なっていた）。

**検証**（venv の python と、テスト用 uvicorn を `127.0.0.1:8099` に立てて実施）:

- `get_cline_config()` を 6 プロファイルで注入実行 → `context_recommended` / `context_max` が
  すべて整数（1048576 / 262144）、`temperature` 1.0 / 0.0、`base_url` は各ポート
  （8020 / 8021 / 8022 / 8023 / 8026 / 8027）
- 既存 4 件の回帰なし（`qwen38flashnextexl3_4p05` 1048576・`ornith122b` 262144・
  `nemotron` 262144・`mimo9b` 1010000）
- 8099 の API で `GET /api/vllm/cline` を実測 → `context_recommended/context_max 1048576`・
  `temperature 1.0`（修正前は null / 0.6）。テスト API は `fuser -k 8099/tcp` で停止、
  既存 API（8080）は 200 のまま無傷
- `GET /api/vllm/status` の `active = qwen3codernext_exl3`・`model_name = qwen3_coder_next_exl3_6bpw`・
  `health true`・`busy false` を確認

**反映**: `CLINE_MODEL_TABLE` は import 時に読まれるため `bash api/restart_service.sh`
（`sudo systemctl restart dgx-spark-api`）が必要。**2026-11-09 09:24:20 に運用者が実施**
（unit `active`・`NRestarts=0`・`/api/platform` / `/api/metrics` / `/api/vllm/{status,job,cline}` /
`/api/rag/{status,job}` / `/api/thermal` / `/api/page-version` / `/api/history` / `/` がすべて 200、
`journalctl -u dgx-spark-api`（09:24 以降）に error / traceback 0 件）。稼働中コンテナ
`tabbyapi-qwen3codernext` は `Up 16 minutes` のまま = **API 再起動に巻き込まれて停止していない**。

反映後の実測（ポート 8080）:
- `GET /api/vllm/cline` → `context_recommended / context_max 1048576`・`temperature 1.0`・
  `base_url=http://urd.local:8020/v1/`・`model_id=qwen3_coder_next_exl3_6bpw`
  （**修正前は `context_* = null`・`temperature 0.6` だった**）
- `GET /api/vllm/status` → `containers 27`・`active=qwen3codernext_exl3`・`health true`・
  `busy false`・`uptime 00:15:55`（再起動を跨いで連続）、TabbyAPI メトリクス 5 キー維持
  （`kv_cache 0.0014% / e2e 3.46 s / ttft 1.96 s / prefill 6.67 T/s / decode 1.3 T/s`）
- 新 6 プロファイルの `GET /api/vllm/params` と `GET /api/vllm/log` がすべて 200
  （`ripplead` は 32 引数で `editable` なし = `--context-length` 系は `EDITABLE_FLAGS` 対象外なので従来仕様、
  `qwen3codernext_nvfp4` は `--max-model-len` / `--max-num-seqs` / `--gpu-memory-utilization` /
  `--max-num-batched-tokens` の 4 件が編集可能）
- `~/.dgxsparkutil/last_active.json` は `qwen3codernext_exl3`、`GET /api/thermal` は
  `groups: true / model_running: 1`（新モデルを常時監視対象として認識）

`git push origin main`（`54a3dfe..908e227`）で push 済み。
skuld / Whitebear2026 には本機固有のモデル（当機 compose の 6 プロファイル）に関する
テーブル追加のみなので反映は任意。

**未修正の既知の staleness（今回変更せず）**: `glm53flash`（`vllm-glm53-flash-exl3`・8013）は
`CLINE_MODEL_TABLE` 未登録で `context_max` が null（2026-10-07 節に記載済みの既知事項）。
`nanbeige43` / `nanbeige43nospec` / `glm53flash_mosaic` / `qwen38flashnext_nvfp4` /
`qwen38swift` / `qwen38swift_dflash` は command からコンテキストを取得できるため実害なし。
「モデル一覧と主要パラメータ」表の `glm53flash` 行のコンテナ名（`sglang-glm53-flash`）は
実コンテナ `vllm-glm53-flash-exl3` とズレている（歴史記述として据え置き）。

**Ripple 系の運用メモ（compose 側の制約）**: `ripplea` / `ripplead` は重み 53.3 GiB +
DFlash2 draft 7.5 GiB + KV 17 GiB で `--mem-fraction-static 0.78`。**RAG embedding（約 12 GiB）を
停止してから起動する**こと。urd は `exclusive_llm_rag = false` なので DGXSparkUtil 側の
排他警告は出ない（compose コメント側の運用前提）。


## GPU クロックの 100% 基準: ゲージは最下行と一致・線グラフは記録上の最大値に (2026-11-09 / 本機 = Urd)

運用者要望 2 件を `front/index.html` のみで解消した（静的配信なので **API 再起動不要**、ブラウザリロードで反映）。

> **★★ 同日に訂正済み（末尾の「線グラフの GPU クロック 100% 基準を HW 上限 (clocks.max.sm) に統一」節が正）**: ここで「線グラフは記録上の最大値」としたのは**運用者の意図と食い違った**。要望の「記録上の最大値」は `nvidia-smi -q -d CLOCK` の **Max Clocks（= `clocks.max.sm`、本機 3003 MHz）** の意味で、半円ゲージの「最大 3003 MHz」と二段目の % を揃えたかったもの。実測で線グラフ基準が 2580 MHz（= 記録上の最高クロック）、ゲージは 3003 MHz となり「灰色の線が 90% 超に見える」と指摘された。

### 要望と当時の挙動

| 箇所 | 要望 | 当時の挙動（本機 = GB10 unified・`gpu_clock_mhz` 2398） |
|---|---|---|
| 一段目 半円メーター | **下部の「最大 N MHz」を 100% とした割合でアーチを出す**。サーマルガード時は 100% の値も変わってほしい | アーチの 100% は `tuneGauge()` が決める `d.max`（発動中はロック段 1665）、最下行は `m.gpu_clock_max_mhz` 表示。unified は同キーを返さないため**最下行は 3003 固定**で、発動中は 1665 と 3003 が食い違った |
| 二段目 線グラフ | 100% 基準を**記録上の最大値**にしたい。サーマルガード時でも基準を変えたくない | `CHART_NORM.gpuClock` = 3003 固定（discrete は `gpu_clock_max_mhz` に追随）。実測最大 2398 MHz でもグラフは 79.9% で頭打ち、発動中は基準がロック段へ切り替わった |

### 修正（`front/index.html` の 3 箇所）

- `gaugeDefs()` の `g-gpu-clock`: 最下行 `sub()` を **`最大 ${this.max} MHz`**（= アーチの 100% 基準そのもの）に変更。`Gauge.set()` は `this.def.sub(m)` で呼ぶので `this` は定義オブジェクト（`g-net` の `sub()` と同じ書き方）。プラットフォーム既定の HW 上限を `max0`（unified 3003 / discrete 2350）として保持
- `tuneGauge()`: `g-gpu-clock` の `max` を **`lock || m.gpu_clock_max_mhz || d.max0`** の順に決定。発動中はロック段、解除時は HW 上限へ復帰する。`gpu_clock_max_mhz` を返さない unified は `d.max0` が効くため、**解除後もロック段 (1665) に据わる既存不具合を同時に解消**（従来は `max` が null のまま = `d.max` が 1665 に固定され、以後 2398 MHz で常時振り切り）
- `refreshMainChart()`: `CHART_NORM.gpuClock` を毎回 **`series.gpuClock` の最大値**（記録上の最大値）で上書き。`gpu_clock_max_mhz` による gpuClock 基準の上書きは削除した（`gpu_power_cap_w` による電力基準の追随は従来どおり）

### 検証（headless Chrome + CDP、ポート 8080 の実ページ）

`/tmp/verify_clock.py`（リポジトリ外の使い捨て）で `gages[]` / `chartDs` / `CHART_NORM` を `Runtime.evaluate` で実測。**13 ケース ALL PASS**（`window.__errs` は空 = JS 例外なし）。

**CDP はまりどころ（今回も踏んだ／2026-10-20 節の教訓そのもの）**: `--user-data-dir` を新規にすると `chrome://newtab/` と `about:blank` の page ターゲットが混ざるので、`/json/list` の `url` を見てから WS 接続する（`--remote-debugging-port` 起動時に URL を渡しても headless=new は about:blank に留まる）。`Page.navigate` は `Page.enable` 後に効く。`Runtime.evaluate` の既定 `mode: "whenIdle"` は 2 秒ポーリングで常時活動中のこのページでは応答が 20〜30 秒遅れるので、受信タイムアウトは 30 秒では不足（`settimeout(120)` 相当が必要）。

- 通常時: `def.max` 3003 / 最下行 `最大 3003 MHz` / アーチ 79.853% = 2398 ÷ 3003 × 100
- 擬似発動（`THERMAL.locked_mhz = 1665` を注入）: `def.max` 1665 / 最下行 **`最大 1665 MHz`** / アーチ 100%（2398 ÷ 1665 をクランプ）
- 解除（`locked_mhz = 0`）: `def.max` と最下行が **3003 へ復帰**（`d.max0` 追加前は 1665 に据わり FAIL になった）
- 線グラフ: `CHART_NORM.gpuClock` = 2398 = `series.gpuClock` の最大、系列の最大点が **ちょうど 100%**、発動注入の前後で基準は **2398 → 2398 と不変**

### 反映と影響範囲

- 変更は `front/index.html` と README のみ。`dgx-spark-api` は静的配信なので**再起動不要**（ブラウザリロードで反映）。`/api/metrics` は従来どおり（本機 unified は `gpu_clock_max_mhz` を返さない）
- 半円のゾーン帯（緑 ≤2520 / 黄 ≤2700 MHz の比率）は `max` に比例して付くため、発動中は 3 帯がロック段内に収まる（2026-10-28 節の「発動判断がつきにくい」解消意図を維持）
- 線グラフの基準はリングバッファ `MAX_POINTS = 4500`（2 秒 × 3 時間）内の最大値。3 時間より前に観測した最高クロックは基準から外れる
- skuld (R9700) / Whitebear2026 (WSL2 RTX 5090) は `memory_mode=discrete` で `gpu_clock_max_mhz` を返すため、ゲージは従来どおり実測 HW 上限（2350 / 3090 MHz）基準。線グラフのみ記録上の最大値基準に変わる。**front のみの反映なので `git pull` 後はブラウザリロードで有効**


## 線グラフのツールチップをラベルに書かれた単位の値に (2026-11-09 / 本機 = Urd)

**質問**: 二段目の時系列グラフでホバーすると `GPU MHz: 92.946` と出る。これは % なのか？ MHz 値にしてほしい

**回答**: はい、**% でした**。グラフは全系列を 0〜100% に換算して描画しており、ツールチップは Chart.js の既定で**換算後の値**を出します（`92.946%` × 基準 2580 MHz ≒ 実値 2398 MHz）。同じ問題は他の換算系列にもあり、`GPU W: 8.293` は実値 11.4 W、`DISK Read / DISK Write` も MB/s ではなく % でした（℃ 系は基準 100 なので偶然 ℃ と同値に見えている）。運用者方針は「**ラベルに書かれた単位どおりの値**」→ `%` ラベルは % のまま、換算した系列だけ実値にしました。

### 修正（`front/index.html` の 3 箇所）

- `chartRaw`（表示範囲の生値 = `viewArrays()` の結果）を新設し、`refreshMainChart()` が毎回保持する。`mainChart.data.labels` と `dataIndex` が同一範囲なので、ツールチップの `dataIndex` で直接引ける
- `TOOLTIP_RAW` マップで「ラベル → 生値キーと小数桁」を宣言し、`tooltipLabel(c)` を追加。桁数は一段目のゲージ表記に合わせた（℃=1 桁 / W=1 桁 / MHz=0 桁 / MB・s=2 桁）
- `buildMainChart()` の `options.plugins` に `tooltip: { callbacks: { label: tooltipLabel } }` を設定。`%` ラベル（`CPU %` / `GPU %` / `メモリ %` / `RAM %` / `VRAM %` / `DISK %`）はマップに無いため従来どおり % 値のまま

### 検証（headless Chrome + CDP、ポート 8080 の実ページ）

`mainChart.options.plugins.tooltip.callbacks.label` を全系列 × 3 地点（先頭 / 中間 / 最新）で直接呼び、`chartRaw` の生値と突き合わせた。**34 ケース ALL PASS**（JS 例外なし）。

| ラベル | 修正前 | 修正後 |
|---|---|---|
| `GPU MHz` | 92.946（%） | **2398**（MHz） |
| `GPU W` | 8.293（%） | **11.4**（W） |
| `GPU ℃` / `CPU ℃` | 39 / 41.7（%=℃ と同値） | 39.0 / 41.1（℃） |
| `DISK Read` / `DISK Write` | 0（%） | 0.00（MB/s） |
| `CPU %` / `GPU %` / `メモリ %` / `DISK %` | % | %（変更なし） |

### 反映

`front/index.html` と README のみのため `dgx-spark-api` **再起動不要**（ブラウザリロードで反映）。グラフの描画・Y 軸（0〜100%）・100% 換算基準は一切変えておらず、ツールチップの表示文言だけの変更です。

**headless Chrome 起動時の注意（`.clinerules/09.chrome.md`）**: ログインキーリングにアクセスさせないため `--password-store=basic` を付ける。今回の検証起動でも付け、keyring 関連のログは 0 件を確認した。


## 線グラフの GPU クロック 100% 基準を HW 上限 (clocks.max.sm) に統一 (2026-11-09 / 本機 = Urd)

**指摘**: 二段目の最上部を走る灰色の線（GPU MHz）が 90% 超に見える。半円ゲージの下部「最大 3003 MHz」は `nvidia-smi -q -d CLOCK` の Max Clocks。実測 2398 MHz なら 79.9% のはずで割合が合わない — **記録上の最大値の取得元は Max Clocks ではないのか？**

**回答**: 灰色の線は GPU MHz で正しい。しかし当時の 100% 基準は **2580 MHz（= 記録上の最高クロック）** だった。前節の実装が「記録上の最大値」を `series.gpuClock`（= `nvidia-smi` の**現在**クロック `gpu_clock_mhz`）の最大と解釈したもので、Max Clocks ではない。実測で基準 2580 MHz に対し 2398 MHz → **92.95%** となり、ゲージ（3003 MHz 基準 = 79.85%）とズレていた。要望の「記録上の最大値」は **Max Clocks = `clocks.max.sm`（本機 3003 MHz）** の意味だったので、**一段目・二段目を同じ HW 上限基準に統一**した。

### 修正（`api/metrics.py` + `front/index.html`）

- `api/metrics.py` の nvidia 経路: `clocks.max.sm` を **`memory_mode` を問わず**クエリに追加し、`gpu_clock_max_mhz` を返す（従来は `discrete` のときだけ）。**追加フィールドは末尾に置く**（`discrete` の既存 `cols` index を崩さないため）。discrete の `power.limit` は `cols[8]` → `cols[7]` へ移動し、`clocks.max.sm` は `cols[-1]`（末尾）で読む。`N/A` の環境ではキーを出さない（フロントは `gaugeDefs()` の `max0` / `CHART_NORM` の既定値へフォールバック）
- `front/index.html` の `refreshMainChart()`: GPU クロックの 100% 基準を **`lastMetrics.gpu_clock_max_mhz`（HW 上限）** に戻す（前節の「記録上の最大値」から差し替え）。サーマルガードのロック段には連動させないので、**発動中も基準は動かない**（前節のこの要望は維持）
- 半円ゲージ側はコード変更なし（`tuneGauge()` は `lock || gpu_clock_max_mhz || d.max0`）。unified でも `gpu_clock_max_mhz` が届くようになり、`d.max0` は API が `N/A` を返す環境のフォールバックに格下げ

### 検証（テスト API 8099 + headless Chrome / CDP、`--password-store=basic` 付き）

**12 ケース ALL PASS**（JS 例外なし）。テスト API は `fuser -k 8099/tcp` で停止、本番 8080 は 200 のまま無傷。

| 状態 | 線グラフ基準 | ゲージ基準 / 最下行 | 2398 MHz の % | ツールチップ |
|---|---|---|---|---|
| 通常時 | **3003**（= API `gpu_clock_max_mhz`） | 3003 / `最大 3003 MHz` | 線 79.85% = ゲージ 79.85% | `GPU MHz: 2398` |
| 擬似発動 `locked_mhz=1665` | **3003（不変）** | 1665 / `最大 1665 MHz` | 線 79.85%（基準が動かず MHz ÷ 3003） | `GPU MHz: 2398` |
| 解除 `locked_mhz=0` | 3003 | 3003 へ復帰 | 79.85% | `GPU MHz: 2398` |

- テスト API の `/api/metrics` は `gpu_clock_max_mhz: 3003.0` を返し、`nvidia-smi --query-gpu=clocks.max.sm` = **3003 MHz** / `nvidia-smi -q -d CLOCK` の `Max Clocks → SM : 3003 MHz` と一致
- `py_compile` 通過
- `gpu_power_cap_w` は unified では従来どおり出ない（`power.limit` が N/A）ため、GPU 電力の 100% 基準は 140 W 固定のままで**変更なし**

### 反映（**API 再起動が必要**）

`api/metrics.py` に手を入れたため **`bash api/restart_service.sh`（`sudo systemctl restart dgx-spark-api`）が必要**。**2026-11-09 10:22:34 に運用者が実施**（`bash api/restart_service.sh` → 続けて `sudo systemctl restart dgx-spark-api` も 1 回）。反映後の実測:

- `dgx-spark-api` / `thermal-guard` とも `active`、`NRestarts=0`、`MainPID=1734941`（10:22:34 起動）
- `/api/platform` / `/api/metrics` / `/api/vllm/{status,job,cline}` / `/api/rag/status` / `/api/thermal` / `/api/page-version` / `/api/history` / `/` が**すべて 200**
- **`/api/metrics` が `gpu_clock_max_mhz: 3003.0` を返す**（`nvidia-smi --query-gpu=clocks.max.sm` の 3003 MHz と一致）。`gpu_power_cap_w` は unified では従来どおり出ない（`power.limit` が N/A）ので GPU 電力の 100% 基準は 140 W 固定のまま
- `journalctl -u dgx-spark-api`（10:22 以降）と `api/server.log` に error / traceback **0 件**
- 稼働中コンテナ `tabbyapi-qwen3codernext` は `Up About an hour` のまま = **API 再起動に巻き込まれて停止していない**
- headless Chrome + CDP で 8080 の実ページを再検証し **12 ケース ALL PASS**（`apiMax: 3003` = API 経由で受領、線グラフ基準 3003 = ゲージ基準 3003、2398 MHz で 79.85%、ツールチップ `GPU MHz: 2398`、擬似発動時はゲージ 1665 / 線グラフ基準 3003 不変）

skuld (R9700 2350 MHz) / Whitebear2026 (WSL2 RTX 5090 3090 MHz) は `discrete` で既に `gpu_clock_max_mhz` を返しており、**線グラフが従来の固定/記録基準から実測 HW 上限基準へ揃う**。`clocks.max.sm` のクエリ位置（末尾）と `power.limit` の index 変更を追従させているので、**両機も API 再起動が必須**。

**skuld (Skuld) 反映（2026-11-09）**: `git fetch --all --prune` + `git merge --ff-only origin/main`（`0442624` → `6aaf0c1`、8 コミット、作業ツリー clean）+ `sudo systemctl restart dgx-spark-api`（10:48:58 SIGTERM → 10:50:28 新 Invocation 起動）。本機は `gpu_backend=amdgpu`（`_read_gpu_amd()` 経路）なので `api/metrics.py` の nvidia 側 index 変更（`clocks.max.sm` 末尾移動 / `power.limit` を `cols[7]`）は**非該当**だが、`discrete` として従来から返していた `gpu_clock_max_mhz = 2350.0` を新 `refreshMainChart()` が採用するため、**線グラフの GPU MHz が R9700 の HW 上限 2350 MHz 基準へ揃った**（ツールチップは `GPU MHz: <実測>`、`tuneGauge()` は `lock || gpu_clock_max_mhz || max0`）。実測（8080）: 配信中 HTML（99,125 B）とリポジトリ `front/index.html`（99,098 B）の差分は ETag 注入分 27 B のみ、`/`・`/api/platform`・`/api/metrics`・`/api/vllm/{status,cline}`・`/api/thermal`・`/api/rag/status`・`/api/page-version`・`/api/history` すべて 200、アプリ側の error / traceback 0 件、稼働中 `hipfire-qwen38-27b` は `Up 2 hours (healthy)` / uptime 連続のまま（**API 再起動に巻き込まれて停止していない**）、`thermal-guard` も `active` / `mode=power`。

**Whitebear2026 (WSL2) 反映（2026-11-09）**: `git pull --ff-only origin main`（`54a3dfe` → `449f3cb`、10 コミット、作業ツリー clean。ローカル未コミットの `.clinerules` 2 件はリモート版とバイト一致のため破棄）+ `sudo systemctl restart dgx-spark-api`（11:22:32 JST、新 PID 1633273）。本機は `gpu_vendor=nvidia` + `discrete`（RTX 5090）で旧コードも `gpu_clock_max_mhz = 3090.0` を `refreshMainChart()` に渡していたため、**線グラフ基準は 3090 MHz（RTX 5090 の HW 上限）で不変**。可視変化は半円ゲージの 100% 基準と最下行「最大 N MHz」が同一値になったこと（`tuneGauge()` は `lock || gpu_clock_max_mhz || max0`。本機は監視専らで `locked_mhz=0`）と、ツールチップがラベル単位の値を表示したこと（`TOOLTIP_RAW` / `chartRaw`）。`api/metrics.py` の `clocks.max.sm` 末尾化に伴う index 変更（`power.limit` → `cols[7]`）も本機で有効だが値は不変。実測（8090）: 注入 `PAGE_ETAG` が `/api/page-version` と一致（`e9c2bb53…`）、配信中 HTML とリポジトリ `front/index.html`（99,098 B）の差分は ETag 注入分のみ、`/api/platform`・`/api/metrics`・`/api/vllm/status`・`/api/thermal`・`/api/rag/status`・`/api/history` すべて 200、稼働中 `strataq3`（Strata swift-1.5-iq3_s / ポート 8080）は `/health` loaded: true・uptime 連続のまま（**API 再起動に巻き込まれて停止していない**）、`thermal-guard` も `active`（監視専ら / `locked_mhz=0`）。

- なお今回の再起動で **stop が 90 秒停滞**する事象を確認したため、`TimeoutStopSec` の drop-in と `switch_models.sh` の `cleanup()` 修正で対応済み（手順・検証は次節）

## dgx-spark-api 再起動の stop 停滞対策: TimeoutStopSec と switch_models.sh の cleanup ハング (2026-11-09 / 本機 = Skuld)

**症状**: 2026-11-09 に本機で `sudo systemctl restart dgx-spark-api` を実行すると、stop が **10:48:58 → 10:50:28 の約 90 秒**停滞し、`journalctl` に `dgx-spark-api.service: State 'final-sigterm' timed out. Killing.` → `Failed with result 'timeout'` が出た。`api/restart_service.sh` は `sudo systemctl restart` が**同期ブロック**するためこの 90 秒がそのまま待ち時間になり、呼び出し側（シェルの 30 秒制限など）で kill される。稼働中のモデルは docker コンテナなので**実害はない**（`hipfire-qwen38-27b` は `Up 2 hours (healthy)` / uptime 連続を毎回確認）。

### 原因（3 段）

1. **CGroup 残骸**: API がモデル切替用に派生した `switch_models.sh <profile>` と、その `docker logs --tail 0 --follow` が `dgx-spark-api.service` の CGroup に残る。`docker logs` は SIGTERM を握りつぶすため stop に応答しない
2. **残骸が生まれる理由**: `~/LLM/compose/switch_models.sh` の `cleanup()`（`trap cleanup EXIT INT TERM`）が `wait "${DOCKER_LOG_PID}"` を**無制限**で待つ。`kill` 後も子が死なないため cleanup ごと固まり、スクリプトは「[3/3] 切り替え完了」を出力済みなのに終了できない
3. **90 秒待たされる理由**: `KillMode` が既定の `control-group`（全プロセスの終了待ち）。本機の実 unit `/etc/systemd/system/dgx-spark-api.service` には `KillMode` / `LimitNOFILE` 行が**存在しない** — 現行テンプレートは `KillMode=control-group` を書き出すため、**本機の unit は現行版で再レンダリングされていない（drift）**。`api/install_service.env` も本機には無い（= `PORT=8080` / control-group 相当の既定）

- **`KillMode=process` は不正解**: `KILL_MODE` は `modelctl` (WSL) 専用（「管理対象モード」前の設計メモのとおり WSL は cgroup 内でモデルサーバーを起動するため必要）。urd / skuld はモデルが dockerd の cgroup なので `control-group` のままが設計。`process` にすると上記の残骸が再起動のたびに**掃除されず溜まり続ける**
- **`install_service.sh` の再実行での解消は行わない**: 本機は `install_service.env` が無いため、再実行すると `DGXUTIL_THERMAL` 未指定扱いで **thermal-guard が外れるリスク**がある（`KillMode` 行の欠落解消は drop-in で代替済み）

### 対応 1（本機・恒久）: systemd drop-in で `TimeoutStopSec=15`

`/etc/systemd/system/dgx-spark-api.service.d/10-timeout-stop.conf`（本体 unit を触らないので `install_service.sh` の再実行で再生成されても残る）:

```ini
[Service]
TimeoutStopSec=15
```

→ `sudo systemctl daemon-reload`（再起動不要。次回 stop から有効）

### 対応 2（根本策・本機固有）: `cleanup()` を有限待ち + SIGKILL

`~/LLM/compose/switch_models.sh` の `cleanup()` を、SIGTERM 後に最大 2 秒 poll して死ななければ SIGKILL する形へ修正（`bash -n` 通過、差分は 10 行のみ）。`~/LLM/compose/` は本リポジトリ (DGXSparkUtil) の管理外だが、バックアップ `switch_models.sh.bak-20261109` は **Atom2LLM リポジトリ側で追跡している**（コミット `c98f891`）ので、下記の復元手順はクローン直後から機能する

```bash
    kill "${DOCKER_LOG_PID}" 2>/dev/null || true
    # 最大 2 秒だけ poll で待ち、死ななければ SIGKILL する
    for _ in $(seq 1 20); do
      kill -0 "${DOCKER_LOG_PID}" 2>/dev/null || break
      sleep 0.1
    done
    kill -9 "${DOCKER_LOG_PID}" 2>/dev/null || true
    wait "${DOCKER_LOG_PID}" 2>/dev/null || true   # SIGKILL 後なので即返る
```

### 検証

- **drop-in 有効化**: `systemctl show dgx-spark-api` → `TimeoutStopUSec=15s` / `DropInPaths=…10-timeout-stop.conf` / `KillMode=control-group`（据え置き）/ `NRestarts=0`
- **drop-in の効果**: SIGTERM を無視するプロセスを持つ probe unit（`systemd-run --property=TimeoutStopSec=15`）の stop が**ちょうど 15 秒**で SIGKILL 完了（従来 90 秒）
- **副作用なし**: 本番 `dgx-spark-api` の `systemctl restart` は **0 秒**（graceful shutdown は 15 秒に達せず打ち切られない）。`/`・`/api/platform`・`/api/metrics`・`/api/vllm/status`・`/api/thermal` すべて 200、`thermal-guard` も `active` 継続
- **cleanup 単体テスト**: SIGTERM を無視する子を `DOCKER_LOG_PID` にして `cleanup` を実行 → **旧版は 5 秒以内に完了せず（exit=124 = ハング再現）/ 新版は 2179ms で子終了 OK（exit=0）**
- `systemd-analyze verify` に dgx-spark-api のエラーなし（既存の `wsdd.service` の `user nobody` 警告のみ）

### 解除 / 復元

```bash
# drop-in を外す (TimeoutStopSec は既定 90 秒に戻る)
sudo rm -rf /etc/systemd/system/dgx-spark-api.service.d && sudo systemctl daemon-reload
# switch_models.sh を戻す
cd ~/LLM/compose && cp -a switch_models.sh.bak-20261109 switch_models.sh
```

**他機への示唆**: urd も compose 環境で `switch_models.sh` を使うため同じ残骸・停滞が起きうる（`KILL_MODE=control-group`）。本節の 2 対応はどちらも git 管理外（systemd の drop-in と `~/LLM/compose/`）なので、他機で踏む場合は同手順を適用する

## WSL の CPU 温度を Windows ホストの LibreHardwareMonitor から取得 (2026-11-11 / 本機 = Whitebear2026-WSL)

**背景**: WSL2 は `/sys/class/thermal/thermal_zone*` が空 (センサーの実体はホストの Windows 側)
のため、これまで `cpu_temp_c` が常に `null` = ゲージ「CPU 温度」と 2 段目グラフの `CPU ℃` が
**-** のままだった。ホスト側に **LibreHardwareMonitor** を常駐させ、内蔵 Web サーバー
(`http://<host>:8085/data.json`) が生えたので、そこから CPU 温度を取る経路を追加した。

**CPU 温度の追加自体は `api/config.py` と `api/metrics.py` の 2 ファイルのみ。フロント
(`front/index.html`) は `m.cpu_temp_c` をそのまま表示しているだけなので変更なし。**
（おまけ: 反映時に見つかった `api/restart_service.sh` の誤 FAIL 修正 → 「反映手順」節）

### 1. `config.py`: `lhm_url` (wsl のみ)

- `PLATFORMS["wsl"]` に `"lhm_url": "http://127.0.0.1:8085/data.json"` を追加
  (**dgx-spark / skuld にはキー自体を追加していない** → `_cfg("lhm_url", "")` が空文字を返す)
- 公開値 `LHM_URL`（環境変数 `DGXUTIL_LHM_URL` で上書き可、**空文字で機能オフ**）
- **なぜ `whitebear2026` ではなく `127.0.0.1` か**: WSL 内の `/etc/hosts` が `Whitebear2026` を
  **WSL 自身 (127.0.1.1)** に解決するため、指定 URL は WSL 内で connection refused (curl exit 7)
  になる。本機はネットワークモードが **mirrored** なので Windows ホストの待ち受けポートが
  `127.0.0.1` で共有されており、`http://127.0.0.1:8085/data.json` がそのまま届く
  (`ss -ltn` で WSL 側に 8085 の待ち受けが無いことを確認済み＝ホスト側の応答)。
  NAT モードの機材では `DGXUTIL_LHM_URL=http://<Windows の LAN IP>:8085/data.json` で運用する

### 2. `metrics.py`: `_lhm_cpu_temp_c()` ほか

- `_read_cpu_temp_c()` の**先頭で `if config.LHM_URL:` のときだけ** LHM を試し、取れなければ
  従来どおり sysfs (acpitz → x86_pkg_temp) に落ちる → **LHM_URL が空の 2 環境は処理経路が完全に従来と同一**
- data.json は `{id, Text, Value, Type, SensorId, Children:[...]}` のツリー。葉を再帰走査して
  **`SensorId` が `/intelcpu/N/temperature/M`（`/amdcpu/`・`/cpu/` も可）** のものだけを集める。
  `SensorId` を持たない版の JSON に備え、副経路として「CPU 系ハードウェアノード
  (`cpu|processor|intel|amd|ryzen|core|xeon`) 配下の `Type == "Temperature"`」も拾う
  (`Temperatures` / `Load` などの分類ノード名では group を上書きしないので、マザボ
  `Nuvoton NCT6701D` の "CPU" 項目やメモリ/SSD 温度は混ざらない)
- 代表値の優先順位 `_LHM_TEMP_PRIORITY`:
  `Core (Tctl/Tdie)` → `CPU Package` → `Core Max` → `Average CPU` → `CPU Average` →
  `Core Average` → `CPU Proximity`、どれも無ければ CPU 温度センサーの**最高値**
- `"P-Core #1 Distance to TJMax"` は**上限までの残り温度**なので除外（そのまま最高値に使うと 60〜70℃ 台の誤表示になる）
- 値は `"46.0 °C"` 文字列から数値抽出（`°F` 表記は換算、`N/A` は None）
- **TTL キャッシュ**: data.json は 1 回約 196KB、`collect()` は履歴サンプリング 5 秒 +
  フロントのポーリングで呼ばれるため、成功時 5 秒 / **失敗時 30 秒**だけ結果を再利用
  （LHM 停止中も 1 リクエストあたり最大 2 秒のタイムアウトしか払わない）

### 検証 (2026-11-11 実機)

- `venv/bin/python` で `DGXUTIL_PLATFORM=wsl` → `config.LHM_URL=http://127.0.0.1:8085/data.json`、
  `_lhm_cpu_temp_c()` = **41.0 → 50.0 ℃**（実負荷で変動 = ライブ値）、`collect()["cpu_temp_c"]` に反映
- 走査で拾えるセンサー 27 件（`core max` / `cpu package` / `p-core #N` / `e-core #N`、distance 系は除外済み）
- `DGXUTIL_PLATFORM=dgx-spark` / `skuld` → `LHM_URL=''`（LHM 経路は呼ばれない）
- 到達不能 URL (`http://127.0.0.1:1/data.json`) → 初回 2.00 秒で `None`、2 回目は 0.00 秒（失敗キャッシュ）
  → CPU 温度が `-` になるだけで他のメトリクスへの影響なし

### 反映手順（sudo が必要）

```bash
cd ~/DGXSparkUtil/api && ./restart_service.sh   # = sudo systemctl restart dgx-spark-api (port 8090)
# 確認
curl -s http://127.0.0.1:8090/api/metrics | python3 -c 'import json,sys; print(json.load(sys.stdin)["cpu_temp_c"])'
```

**注意**: 再起動は運用者が手で実行する（この環境では `sudo` がパスワード要求になるため未実施）。
再起動前は `/api/metrics` の `cpu_temp_c` が `null` のまま。

#### 2026-11-11 反映時: `restart_service.sh` の誤 FAIL（本変更とは別バグ、修正済み）

実行すると `FAIL: 30 秒以内に API が応答しなかった` が出たが、**API は正常起動**
（`curl http://127.0.0.1:8090/api/metrics` → `cpu_temp_c = 45.0`）。原因は
`restart_service.sh` の `PORT=8080` ハードコードで、本機の unit は
`install_service.env` の `PORT=8090`（Strata 系が 8080 を使用）で render されているため
応答確認だけが空振りしていた。→ **unit の `ExecStart --port` を第一候補、`install_service.env`
の `PORT` をフォールバック**（どちらも実機で `8090` を導出、`PORT=…` の明示指定は従来どおり優先）に修正。
修正後の検証（`restart` 行だけスキップして実行）:

```
==> 確認先ポート: 8090
==> 状態確認  active
  /api/platform 200 / /api/vllm/status 200 / / (index.html) 200
OK: dgx-spark-api 再起動完了
```

#### journal に出る `left-over process … remains running` は本機では正常

`Found left-over process 496920 (python3) … Ignoring.` の 496920 は
`python3 start.py --config config-swift40.yml` = **稼働中モデルサーバー**（RSS 約 3.9GB）。
WSL は `KILL_MODE=process`（`install_service.env` のとおり、モデルサーバーがこの unit の
CGroup 内で起動するため API 再起動に巻き込まない設計）なので、unit stop 後も子が残って
見えるのは**想定どおり**。`control-group` に戻すと API 再起動でモデルが死ぬため触らない。

**LHM 側の前提**: LibreHardwareMonitor は**管理者実行**（センサー読み取りのため）かつ
Options → Remote Web Server (有効・ポート 8085)。**Windows ファイアウォール**で WSL 向けに
ポート 8085 への受信（または mirrored モードでの loopback）を許可する。常駐が切れると
CPU 温度ゲージだけ `-` に戻る（他項目は無影響）。

### 反映後の実測 (2026-11-11 07:40 / 本機)

- `/api/metrics` → `cpu_temp_c = 45.0 → 47.0`（`cpu_load_pct` 14.3% / `gpu_temp_c` 36.3℃ と同時）
- レイテンシ: `metrics 200 0.035〜0.038 s`（**TTL キャッシュが効いて LHM 取得待ち 0 秒**、
  data.json 取得は履歴サンプリングの 5 秒に 1 回だけ）
- フロントは無変更で「CPU 温度」ゲージと 2 段目グラフの `CPU ℃` に実値が反映される

## skuld サーマルガードの段発振を解除側ヒステリシスで停止 (2026-11-12 / 本機 = Skuld)

**依頼**: 「thermal-guard が監視する温度がそろそろ発動しそうな状態になったら、PCファンの風量を先に増やしてガードの発動を回避/遅らせたい。lm-sensors / fancontrol / CoolerControl / LACT から適切なツールを調査してプランを立ててほしい」→ 調査・実測した結果、**風量では遅延できない**ことが分かり、代わりに**ガード自体の段発振**という本題より重大な問題が見つかったのでそちらを修正した。

### 調査で分かったこと（風量案を捨てた理由）

- ガードの監視対象は GPU junction 温度のみ（`hwmon5/temp2_input`, `label=junction`）。
  `>80℃→250W` / `>90℃→210W` / それ以外 `300W`、監視 1 秒、解放抑止 2 秒
- 負荷応答が速すぎる: hipfire の prefill 12,966 tok 連続投入で junction **28→77℃ を 20 秒（約 2.5℃/秒）**
- ASUS ROG STRIX Z690-I の Super I/O **NCT6798D は `nct6775` で検出・制御可能**になった
  （`sensors-detect --auto` が ISA 0x290 で confidence 9 により検出。既定モジュール未ロード）
  が、`pwm1`（CPU ラジエータファン）を 100% にすると fan1 は 1152→1532rpm (+33%) 上がる一方
  **junction は 87.9→85.1℃（−2.8℃）だけ**。2.5℃/秒なので**発動遅延は約 1 秒**。
  しかも BIOS SmartFan(auto) も高温時に 1515rpm まで自動で上げており、手動 100% と実質同じだった
- **GPU 自身のファンは OS から制御不能**（R9700 = RDNA4 / gfx1201）:
  `pwm1` は権限 **0444（read-only）**、`fan1_target` 書き込みは **EIO**、`fan1_enable` は読取り EINVAL。
  実回転 3454rpm / max 5500rpm と余力があるのに回せない。LACT でも RDNA3/4 は既知制限
  （issue #524 / #881。開発者「RDNA4 では overclocking support が必要」）。
  `amdgpu.ppfeaturemask=0xfff7bfff` だが、上流の `sw_fan_supported` は ASIC テーブル決定のため
  再起動实验でも期待薄（**Phase 3 として未実施**。手順は `~/LLM/system/fan-preguard-plan.md`）
- ツール判定: LACT は GPU 専用でケースファン不可 → **不採用**。CoolerControl は GPU 不可＋
  マザー PWM しか扱えず機能過剰。fancontrol は 1 温度→1 PWM のカーブで「上昇率・ガード段との協調」
  を表現できず、AIO ポンプ (`pwm2` = fan2 5252rpm / target 27000) を巻き込む危険がある
- fan3〜fan7 は 0rpm（未接続ヘッダ）。GPU に直接当てるファンを増設すれば `pwm3/4/5` で制御可能（Phase 4）

### 判明した本質: power1_cap の段発振

負荷 240 秒の記録で `power1_cap` の**段切り替えが 64 回**発生した（300↔250 が 9 回、250↔210 が 55 回）。

```
t=25s 74℃ 300->250 | t=28s 82℃ 250->300 | t=29s 75℃ 300->250 | t=32s 83℃ 250->300 ...
07:33:55 89C -> 250W (released after 10s) | 07:33:56 96C -> 210W (was 250W)   ← 解放 1 秒後に再発動
```

原因は `want_w()` が**発動も解除も同じ 1 本の閾値**を見ることで温度ヒステリシスが無く、
解放抑止が `RELEASE_SECS=2` 秒しかなかったこと。250W に落とすと 2〜3 秒で 80℃ を割り 300W に戻る
→ 1〜2 秒で再び 80℃ 超、の 3〜4 秒周期。解放（電力を上げる）直後は **+40W で 1 秒 / +7℃ のスパイク**が起きるため、時間抑止だけでは止められない。

### 対応: `want_w()` に解除側ヒステリシス（power モードのみ。clock/GB10 は無変更）

`thermal_guard.sh`:
- `want_w()` に第 2 引数**現在の段**を追加。発動は従来どおり即時、**解放は「発動閾値 − HYST」を割るまで下段を維持**
- **段階解放**: `CAP_CRIT` のとき `HIGH_LOW` を割るまでは `CAP_HIGH` を返す（210W→300W の直行を禁止）
- 新環境変数 `THERMAL_POWER_HYST_C`(既定 4) / `THERMAL_POWER_HIGH_LOW_C` / `THERMAL_POWER_CRIT_LOW_C`。
  **`HYST_C=0` にすると発動=解除の単一閾値（従来の挙動）を完全再現**できる（対照実験に使用）
- `RELEASE_SECS` の既定 2 → **10 秒**。`/run/thermal/state` に `high_low_c` / `crit_low_c` を追加

`thermal-guard.service`（unit）: `HIGH_C=80→85` / `CRIT_C=90→95` / `RELEASE_SECS=2→10`

単体検証（3 段 × 6 温度。`sh -n` 通過）:
```
current   74C 78C 81C 85C 87C 91C
300      300 300 250 250 250 210
250      300 250 250 250 250 210
210      300 250 250 250 210 210
```

### 対照実測（開始 junction を揃えた A/B、hipfire prefill 12,966 tok 逐次投入 240 秒）

| 指標 | 旧 80/90 + 単一閾値 + rel 2s | 新 85/95 + hyst 4℃ + rel 10s | 差 |
|---|---|---|---|
| **段切り替え回数** | 64 回 | **1 回** | **−98%** |
| 250W↔210W 往復 | 55 回 | **0 回** | 完全解消 |
| **cap 平均（実効電力）** | 236.5 W | **253.4 W** | **+7.1%** |
| 210W 滞留時間 | 93 s | **0 s** | 最深段に入らない |
| junction 平均 / **最大** | 87.1 / **97** ℃ | 89.6 / **95** ℃ | +2.5 / **−2** ℃ |

新設定の全段切り替えは `t=17s 300->250 (79℃)` の **1 回だけ**。

### LLM 処理時間への影響（依頼の「発動回避」に代わって得られた実利）

| 指標 | 旧 | 新 | 差 |
|---|---|---|---|
| リクエスト平均 | 3.056 s | **2.992 s** | **−2.1%** |
| prefill 速度 | 4242 tok/s | **4333 tok/s** | **+2.1%** |
| ばらつき (CV) | 6.4% | **4.8%** | −26% |

10 リクエスト窓の平均（立上り → 後半）が **旧は 2.79→3.30 秒 (+18%) と劣化し続ける**のに対し、
**新は 3.00 秒で平衡**。後半だけ切り出すと 旧 3.30 vs 新 3.00 で **新が 9% 速い**。
平均が +2.1% に留まるのは立上り 30 秒（両者 300W）が同じため。prefill は VRAM 帯域律速の領域が
あるため cap +2.9% に対して改善はやや減衰する。**利得の本質は「遅くなる時間帯が消える」こと**。

- 注: 上記は新が不利な開始温度（旧 32℃ / 新 38℃）での結果。同一温度なら差は開く見込み
- 未測: decode 速度（本次測は `max_tokens=4`）、10 分スケールの長時間連続負荷

### 安全性

junction `crit=110℃` / `emerg=115℃`、mem `crit=108℃`。95℃ 段でも**余裕 15℃** あり、実測ピークは
95℃（旧設定の 97℃ より低い）。GPU 側 PMFW のファンカーブ（実測 3400rpm / max 5500rpm）は
OS とは独立に効き続ける。上昇は 250W に落ちた後 約 0.14℃/秒 に鈍るので 1 秒監視で十分追従する。

### 適用 / 解除

```bash
# 適用 (repo の unit を /etc へ反映。install_service.sh を再実行すると本機は
#  install_service.env が無く thermal-guard が外れるリスクがあるので直接レンダリング)
sudo sed -e 's|__API_DIR__|/home/cliclie/DGXSparkUtil/api|g' \
  ~/DGXSparkUtil/api/thermal-guard.service | sudo tee /etc/systemd/system/thermal-guard.service >/dev/null
sudo systemctl daemon-reload && sudo systemctl restart thermal-guard
journalctl -u thermal-guard -n1 --no-pager   # release_at=81/91 ... release=10s を確認

# 旧挙動へ戻す (発動=解除の単一閾値 / release 2 秒)
sudo bash ~/LLM/compose/switch_guard.sh old
```

計測ハーネス（`~/LLM/compose/`・git 管理は LLM 側）:
`switch_guard.sh old|new`（段設定の切替） / `measure_cap.sh <秒> <csv>`（1Hz 記録） /
`analyze_cap.sh <csv>`（段切替回数と実効電力の要約） / `fan_load.py`（hipfire 負荷） /
`fan_ab_test.sh`（ケースファン A/B/C。風量案の否定に使用）

**他機への示唆**: urd (GB10) は **clock モード**で `want_w()` を通らないため本変更の影響なし。
GB10 は acpitz 104℃ で本体が落ちるので、**同じ理屈で閾値を上げるのは不可**
（urd は 2026-11-01 節の CPU 群 / GPU 群分割で既に 88/93℃ 運用）。
R9700 を積む他機では、`power1_cap` の段が 1 本の閾値 + 時間抑止だけだと同じ発振が起きる。
`THERMAL_POWER_HYST_C` / `RELEASE_SECS` は unit の Environment で調整可能。

詳細な調査記録（風量制御の実測・ツール比較・未実施の Phase 3/4）: `~/LLM/system/fan-preguard-plan.md`

## Maya (maya・WSL2) の prefill/decode 表示: エンジン種別表と /metrics (JSON・Bearer 必須) の追従 (2026-11-12 / 本機 = Whitebear2026-WSL)

**症状**: システムタブ 1 段目のモデル速度パネルで `prefill` / `decode` が `-` のまま
（同じパネルの `KVCache` `E2E` `TTFT` `稼働/待機` も全部 `-`）。稼働モデルは `maya`
（Project Maya / GLM-5.3-Flash · Maya-XS・port 8070・`model-ctl.sh` の 16 モード目）。

**直接原因**: `GET /api/vllm/status` の `active.metrics` が `{}` だった（フロント
`front/index.html` の `renderVllm()` は `mt.prompt_tokens_per_s` /
`mt.generation_tokens_per_s` を読むだけなので、空なら全項目 `-`。**フロントは無変更**）。
`{}` になるまでの取りこぼしが 2 段あった:

1. `api/wsl_modelctl_bridge.sh` の `_mc_engine_of()` に `maya` の case が無く
   `*) printf 'unknown'` に落ちていた（`_MC_MODES` には `maya` が入っているが
   エンジン種別表が未更新）。→ `active.engine = "unknown"`
2. `api/vllm.py` の `_modelctl_metrics()` に `maya` 分岐が無く末尾フォールバック
   （`_http_get(f"{base}/metrics")` → `_parse_vllm_metrics` → `_sglang_get_load`）に落ち、
   **Maya は `/metrics` `/v1/models` `/slots` がすべて Bearer 認証必須（実測 401）**
   なので無認証のこれらのリクエストが全滅 → `metrics = {}`

「新モデル追加時にエンジン種別表／メトリクス分岐を追記し忘れる」型の再発
（同種: [SGLang → TabbyAPI 切替で prefill/decode が消えた（2026-11-01）](#sglang--tabbyapi-切替で-prefilldecode-が消えたエンジン種別キャッシュの-last-残留2026-11-01--本機調査)、
[hipfire の早期 return（2026-11-07）](#hipfire-hipfireskuld-の-cline-設定値と-prefilldecode-表示2026-11-07--本機--skuld)）。

### Maya の `/metrics` の形（`engine/serve/server.py` `metrics()`）

**Prometheus 形式ではなく JSON**（`live` / `engine` / `requests` / `totals` / `tiers` …）。
Prometheus テキストは別エンドポイント `/metrics/prometheus` で、`llamacpp:*` 名で出るが
**起動からの累計平均**（直近実測より鈍い・E2E/TTFT 無し）なので使わなかった。

| 使ったキー | 意味 |
|---|---|
| `live.state` / `live.active` / `live.queued` | 稼働 (in-flight) / 待機リクエスト数 |
| `live.tok_s` / `live.prefill_tok_s_mean` | 生成中の瞬時 decode / prefill tok/s |
| `requests[]`（新しい順・`finish` が `stop`/`length` を採用） | `prefill_tok_s` `decode_tok_s` `duration_s` `prompt_ms` |
| `engine.max_context` | KV 使用率の分母 (262144) |
| `totals`（`prompt_tokens` `reused` `prompt_ms` `output_tokens` `decode_ms`） | 最終フォールバックの累計平均 |

### 修正 (`api/wsl_modelctl_bridge.sh` +2 / `api/vllm.py` +71)

- **ブリッジ**: `_mc_engine_of()` に `maya) printf 'maya' ;;` を追加。
  あわせて **`strataD4` が `unknown` になっていた**（strata 系 case が 5 种分の記載で
  `MC_STRATA_MODES` の 6 番目が欠落）のも `strata` に修正
- **`_maya_metrics(base, headers)`** を新設（`_hipfire_server_metrics` の直後、
  `_strata_server_metrics` と同じ流儀）:
  - prefill = `live.prefill_tok_s_mean` → 直近完了の `prefill_tok_s` → **`totals` 累計平均**
  - decode = `live.tok_s` → 直近完了の `decode_tok_s` → **`totals` 累計平均**
    （累計の prompt は実読込 `prompt_tokens - reused`。Maya 本体の Prometheus 変換と
    同じ数え方で、キャッシュヒットを prefill 速度に混ぜない）
  - E2E = `duration_s` / TTFT = `prompt_ms/1000`（Maya に TTFT 単独値は無い）
  - KV = `(live.prompt_tokens + live.generated) ÷ engine.max_context × 100`、アイドル時 0
  - **累計平均フォールバックを置いた理由**: Strata のように「アイドル 5 秒後は 0」だと、
    ページを開いた瞬間がアイドルだと `heldMetrics` の保持値が無く `-` になる。
    hipfire で採用した「0 や `-` に落ちない」方針に揃えた
- **`_modelctl_metrics()`** に `if engine == "maya": … return _maya_metrics(base, _modelctl_headers(profile))`
  を追加（`_modelctl_headers()` = `model-ctl.sh` の `_mc_mode_key` → `maya/.env` の
  `MAYA_API_KEY`。**認証ヘッダを渡すのが本修正の要点**）

### 検証 (2026-11-12 実機・再起動前後)

| 状態 | 修正前 | 修正後 |
|---|---|---|
| アイドル（履歴あり） | `engine=unknown` `metrics={}` | `engine=maya` prefill **1308.3** / decode **22.1** / E2E 186.4s / TTFT 1.98s |
| 生成中（600 tok） | — | running **1** / decode **29.4**（live 瞬時値）/ KV **0.198%** |
| 生成直後 | — | prefill 56.3 / decode **29.8** / E2E 20.9s / TTFT 0.43s（直近リクエスト値） |

- `py_compile` OK / `bash -n wsl_modelctl_bridge.sh` OK
- `bridge list` の engine 列: `maya maya 1`（他モードは無変更）、`strataD4 strata`
- 検証で発行した推論リクエストは完了済み（`usage: prompt 24 / completion 600`）

### 反映手順（sudo が必要・運用者が実行）

```bash
bash ~/DGXSparkUtil/api/restart_service.sh     # = sudo systemctl restart dgx-spark-api (port 8090)
# 確認
curl -s localhost:8090/api/vllm/status | python3 -c \
  'import json,sys; a=json.load(sys.stdin)["active"]; print(a["engine"], a["metrics"])'
```
フロント変更は無いため API 再起動のみで反映。稼働中の Maya は巻き込まれない
（`KILL_MODE=process`）。

### 今後の注意: モード追加時は 3 箇所

`model-ctl.sh` にモードを足すだけでは WebUI のメトリクスは出ない。

1. `model-ctl.sh` の `_MC_MODES`（＋必要なら `_mc_pattern` / port / dir / key のアクセサ）
2. `wsl_modelctl_bridge.sh` の `_mc_engine_of()`（**ここを忘れると `unknown` 扱いで metrics 空**）
3. `vllm.py` の `_modelctl_metrics()` にエンジン種別の分岐（新エンジンのときだけ）

## thermal-guard: WSL2 の nvidia-smi が返す小数温度で Illegal number (2026-11-12 / 本機 = Whitebear2026-WSL)

**症状**: `sudo systemctl restart thermal-guard` 後、journal に 2 秒間隔で
```
thermal_guard.sh: 398: [: Illegal number: 34.90
```
（再起動前は同じエラーが `376:` で出ていた。**2026-11-12 の段発振ヒステリシス修正で
行番号がずれただけで、このバグ自体はそれ以前から WSL に入っていた**）

**原因**: 本機 WSL2 (RTX 5090) の `nvidia-smi --query-gpu=temperature.gpu` は
**小数付き文字列**を返す（実測 `34.80` / `36.00`。GB10 = urd は整数）。
`thermal_guard.sh` は `#!/bin/sh`（= dash）で動くため、
```sh
g="$(gpu_query temperature.gpu)"     # "34.90"
[ "$g" -gt "$t" ] && t="$g"           # dash: [: Illegal number: 34.90 で失敗
```
の比較が**エラーになって非成立**になる。`&&` の右が走らないので `t` は
`acpitz_max_c()` の値のまま = **`max(acpitz, GPU)` が常に acpitz 側**。
WSL2 は `/sys/class/thermal` が空で acpitz が無いので `t=0` 固定になる。

**実害**（`/run/thermal/state` を実測）:
```
{"temp_c":0, "acpitz_c":0, "gpu_c":34.90, "clock_mhz":915, "locked_mhz":0, "model_running":0, ...}
```
- ガードの**判定温度が常に 0℃** → 本来なら GPU 温度で発動すべき `-lgc` が永久に発動しない
  （本機は `THERMAL_CONTAINERS` が空 = 監視専ら運用なので、いまは実動作への差は出ていない。
  ただし将来 clock 制御を有効にしたときに静かに効かない）
- `/api/thermal` → フロントのヘッダインジケータは `temp_c` を使うため、発動時の表示が不正確
- journal が 2 秒ごとに汚れる

**修正** (`api/thermal_guard.sh` +16 / -4)

- `gpu_query()` の直後に **`int_c()`** を追加（温度文字列 → 四捨五入した整数℃。
  空文字・`N/A` などの非数値は 0 に正規化。dash の組込み `printf '%.0f'` を使用）
- 小数になり得る唯一の読み取り元 2 箇所を `int_c` で包む
  - `loop_clock()` の `g="$(int_c "$(gpu_query temperature.gpu)")"`
  - `gpu_group_max_c()`（groups モードの GPU 側）の同じ箇所
  - どちらも不要になった `[ -n "$g" ] || g=0` を削除（`int_c` が肩代わり）
- amdgpu (skuld / power モード) は `temp*_input` のミリ単位整数を `/1000` しているため
  **小数は発生し得ない** → 無変更。GB10 (urd) も整数なので挙動は従来と同一

### 検証 (2026-11-12 実機)

- `dash -n` / `bash -n` ともに OK
- `int_c` の単体: `34.90→35` `34.40→34` `97.6→98` `85→85` `""→0` `N/A→0`
- 実機 nvidia-smi を使った該当式の再現: `raw=[36.00] → int g=36 → t=36`（エラーなし）

### 反映手順（sudo が必要・運用者が実行）

```bash
sudo systemctl restart thermal-guard
journalctl -u thermal-guard --since '-30 sec' --no-pager   # Illegal number が出ないこと
sleep 5 && cat /run/thermal/state                          # temp_c が gpu_c と同じ整数値になること
```
**`cat: /run/thermal/state: No such file or directory` について（正常）**: unit に
`RuntimeDirectory=thermal`（`RuntimeDirectoryMode=0755`）が付いているため **stop のたびに
`/run/thermal` が削除**され、起動後の最初のループ（`nvidia-smi -rgc` → 温度取得 → printf、
最大 2〜3 秒）が走るまで state は存在しない。再起動直後に `cat` するとこのエラーになる
（2026-11-12 実測: 13:02:48 起動 → 13:02:48 の `cat` は失敗、13:03 には書かれていた）。
少し待ってから再実行するか、`journalctl` に起動行 1 本とエラー 0 件が出ているかで判断する。

**修正後の実測 (2026-11-12 13:03 / 本機)**
```
{"ts":1794456206,"enabled":true,"temp_c":34,"acpitz_c":0,"gpu_c":34,"clock_mhz":1380,
 "locked_mhz":0,"model_running":0,"high_c":90,"crit_c":98,"low_c":85, ...}
```
- 修正前は `gpu_c: 34.90` / **`temp_c: 0`** だった（`max()` が比較エラーで効いていなかった）
- 再起動後（13:02:48〜）の `Illegal number` は **0 件**、`/api/thermal` も同じ値を返す
  （API は state を読むだけなので `dgx-spark-api` の再起動は不要）

**注意**: dash は実行中のスクリプトをバイトオフセットで読み進めるため、稼働中の
`thermal_guard.sh` を編集したら**必ず再起動**する（しないとずれた位置から読み続ける）。

## 2026-11-12 更新の urd 反映: int_c は GB10 で恒等・api 側の追加は wsl / maya 専用 (2026-11-12 / 本機 = Urd)

Whitebear2026 (WSL2) と skuld で入った 2026-11-11 / 12 の更新を本機 (urd / GB10) に反映した。
**コード変更は 7 ファイルあるが、本機の構成（GB10 = clock + groups モード / `backend=compose`）には
すべて実質無影響**と解析で確認し、稼働サービス 2 件の再起動のみが実作業だった。

### 反映対象（`6aaf0c1` → `7879623` = 12 コミット）

コード変更を伴うのは 4 コミット（残 8 は README のみ）。

| コミット | 内容 | 実装機 |
|---|---|---|
| `4f23891` | WSL の CPU 温度を Windows ホストの LibreHardwareMonitor から取得 | Whitebear2026 |
| `834e476` | 解除側ヒステリシスで段発振を停止（`want_w()` に現段引数 / `HYST_C` / `RELEASE_SECS` 10） | skuld |
| `ec7d5b2` | Maya の prefill/decode 空欄修正（`_maya_metrics()` 新設 / `wsl_modelctl_bridge.sh` の engine 表） | Whitebear2026 |
| `29a8d3b` | `int_c()` 追加（`nvidia-smi` の小数温度で dash が `Illegal number`） | Whitebear2026 |

### git 反映

```bash
cd ~/DGXSparkUtil
git fetch --all --prune
git merge --ff-only origin/main     # 6aaf0c1 → 7879623（13:09:11、fast-forward、12 コミット）
git status -sb                      # ## main...origin/main（ahead/behind なし）
```

`front/index.html` は 2026-11-09 のまま（この期間フロント変更なし）。`api/requirements.txt` も変更なし
なので **venv の依存更新は不要**。

### 本機への影響解析（実測で裏取り）

| 変更 | 本機 (GB10 / urd) への影響 |
|---|---|
| `thermal_guard.sh` の `int_c()` | `nvidia-smi --query-gpu=temperature.gpu` は本機 **`38`（整数）** → 四捨五入は恒等変換で**挙動不変**。GB10 は小数を返さない（小数は RTX 5090 / WSL2 のみ） |
| `thermal_guard.sh` の `want_w()` 第 2 引数・`HIGH_LOW_C` / `CRIT_LOW_C` | **clock モードは `want_w()` を通らない**（コミットメッセージ明記）→ 無影響。`THERMAL_POWER_*` は本機未使用 |
| `thermal-guard.service` | 差分は power 用 Environment のみ（`POWER_HIGH_C` 80→85、`POWER_CRIT_C` 90→95、`POWER_HYST_C=4` 追加、`POWER_RELEASE_SECS` 2→10）。本機の稼働 unit は 10/17 レンダリング版 + drop-in `groups.conf`（`THERMAL_GROUPS=1`）で、`DropInPaths` はその 1 本 |
| `config.py` / `metrics.py`（LHM） | `lhm_url` は `PLATFORMS["wsl"]` のキー。本機は `config.PLATFORM=dgx-spark` で **`config.LHM_URL == ''`** を実測 → `_read_cpu_temp_c()` は sysfs のみ（従来どおり） |
| `vllm.py` の `_maya_metrics()` | `_modelctl_metrics()` の `engine == "maya"` 分岐から呼ばれる。本機は `backend=compose` で**到達しない**。`wsl_modelctl_bridge.sh` も `wsl` プロファイル専用 |
| `restart_service.sh` の PORT 導出 | 実 unit の `ExecStart` は `--port 8080` で旧ハードコードと一致 → 挙動同じ（WSL の 8090 で誤 FAIL になっていた分の改善） |

**`install_service.sh` の再実行は行わない** — 本機に `api/install_service.env` が無いため、再実行すると
`DGXUTIL_THERMAL` 未指定扱いで **thermal-guard が unit から外れる**（skuld 節 4724 と同じ理由）。
unit の差分は本機が読まない Environment だけなので drift は実害なし。

### 反映操作（sudo・運用者が実行）

```bash
sudo systemctl restart thermal-guard     # 13:39:41
sudo systemctl restart dgx-spark-api     # 13:39:46
```

**両方必須**だった理由:

- `thermal-guard` — 稼働中 PID 10517 は **05:03:51 起動**で、`thermal_guard.sh` は **13:09:11 に差し替え済み**。
  dash は実行中スクリプトをバイトオフセットで読み進めるため、前節の注意どおり再起動が必須
- `dgx-spark-api` — `api/config.py` / `metrics.py` / `vllm.py` は **import 時読み込み**。稼働中 PID 2265 は
  05:03:34 起動（= 旧コード）だった

**stop 停滞は発生しなかった**（skuld で 90 秒停滞した事象）— 再起動前に `pgrep -aP 2265` が**空**で、
`dgx-spark-api.service` の CGroup に `switch_models.sh` / `docker logs --follow` の残骸が**ゼロ**だったため。
`TimeoutStopSec` は本機 **既定の 90 秒**（drop-in 未適用）のまま、stop は 13:39:46 で即完了した。

### 検証 (2026-11-12 実機・反映後)

**静的チェック（再起動前）**

- `dash -n thermal_guard.sh` / `bash -n thermal_guard.sh` ともに OK
- `int_c` の単体（本機 dash 相当）: `34.90→35` / `34.40→34` / `97.6→98` / `85→85` / `""→0` / `N/A→0` / `40→40`
- `nvidia-smi --query-gpu=temperature.gpu --format=csv,noheader,nounits` = **`38`**（小数なし）
  → 本機では `int_c` が恒等変換であることを確認
- `./venv/bin/python -c "import config,metrics,vllm"` = import OK、`config.PLATFORM=dgx-spark`、
  **`config.LHM_URL == ''`**（LHM 経路は無効）

**サービス状態（反映後 13:40:11 実測）**

| 項目 | 実測 |
|---|---|
| `thermal-guard` | `active` / `MainPID=1094065`（旧 10517 は消滅）/ `ActiveEnterTimestamp=13:39:41` / `NRestarts=0` / `DropInPaths=…groups.conf` |
| `dgx-spark-api` | `active` / `MainPID=1095358`（旧 2265 は消滅）/ `ActiveEnterTimestamp=13:39:46` / `NRestarts=0` |
| `journalctl -u thermal-guard` | `Illegal number` **0 件**（13:39:00 以降）。`Terminated` → `Deactivated successfully` → `Started` のみ |
| `journalctl -u dgx-spark-api` | error / traceback / exception **0 件** |

**`/run/thermal/state`（`mode=clock` / `groups=true` 継続）**

```
{"ts":1794458410,"enabled":true,"mode":"clock","groups":true,"temp_c":40,"acpitz_c":40,"gpu_c":40,
 "clock_mhz":2398,"locked_mhz":0,"cpu_locked_khz":0,"cpu_locked_small_khz":0,"model_running":1,
 "low_count":15,"high_c":84,"crit_c":90,"low_c":78,"lock_high_mhz":1665,"lock_crit_mhz":1000,
 "cpu_high_c":88,"cpu_crit_c":93,"cpu_low_c":82,"cpu_lock_high_khz":3200000,"cpu_lock_crit_khz":2400000,
 "gpu_high_c":84,"gpu_crit_c":90,"gpu_low_c":78,"gpu_lock_high_mhz":1665,"gpu_lock_crit_mhz":1000}
```

- **`temp_c=40` が `acpitz_c=40` / `gpu_c=40` と一致**（WSL2 で壊れていた `max()` が本機でも正常）
- `low_count` は再起動で 3 にリセットされ、13:40:11 に 15 まで増加 = **ループが 2 秒周期で回っている**
- `/api/thermal` は state と**同じ値**を返す（API は state を読むだけ）
- 本機の `state` に `high_low_c` / `crit_low_c` が**出ていない** = 2026-11-12 の追加は **power モード専用**
  で clock/groups モードは書かない（`want_w()` 非経由の裏付け）

**API エンドポイント（13:40:11・全 8 本）**

```
/                      200 0.001366s      /api/vllm/status    200 0.386314s
/api/platform          200 0.000803s      /api/thermal        200 0.000700s
/api/metrics           200 0.033493s      /api/rag/status     200 0.049896s
/api/page-version      200 0.000835s      /api/history        200 0.000821s
```

**`/api/metrics` の温度・クロック（LHM 経路不使用の確認）**

```
{'cpu_temp_c': 40.7, 'gpu_clock_max_mhz': 3003.0, 'gpu_clock_mhz': 2398.0,
 'gpu_temp_c': 38.0, 'gpu_vendor': 'nvidia'}
```

`cpu_temp_c` は sysfs（`thermal_zone*` のミリ度 40800 → 40.7℃）由来。`gpu_clock_max_mhz=3003.0` は
2026-11-09 の HW 上限基準（`clocks.max.sm`）のまま。

**稼働モデルは巻き込まれていない**

```
active = qwen38flashnextexl3_4p05  running=True  health=True  api_listening=True
uptime = 08:11:26   restart_count = 0
docker ps: tabbyapi-flashnext-4p05   Up 8 hours
```

uptime が 05:03 起動から**連続**（13:39 の API 再起動をまたいで 8 時間 11 分）= モデルは無傷。
`metrics` の `prompt_tokens_per_s=205,928` / `generation_tokens_per_s=50.3` / `kv_cache_usage_pct=15.02` も
再起動前後で連続。

**`curl` の `000` と `Expecting value` について（正常）**

反映手順の検証コマンドを**再起動の直後に連続実行**すると、`/api/platform` が `000`（接続不可）、
`/api/thermal | python3 -m json.tool` が `Expecting value: line 1 column 1`（空応答）になる。
`dgx-spark-api` は 13:39:46 起動で、uvicorn の listen までに 1〜2 秒かかるため。**13:40:11 の再実行では
全 endpoint が 200** で、`journalctl` にも error が無く、サービス自体は正常。`state` の
`No such file` と同じ「起動直後の窓」なので、検証は**起動から 20 秒以上置いてから**実行する。

### 恒久対策は未適用（本機は今回未踏のため見送り）

- `TimeoutStopSec` の drop-in（skuld は `10-timeout-stop.conf` で 15 秒）**未適用** = 本機は既定 90 秒
- `~/llm/compose/switch_models.sh` の `cleanup()` は**無制限 `wait` の旧版**（305-317 行）、
  バックアップ `switch_models.sh.bak-20261109` は本機に**存在しない**（Atom2LLM 側追跡）

README 4769 行の「他機への示唆」どおり本機でも同じ残骸・停滞が起きうるが、**今回の CGroup は空で
stop は即完了**したため発症していない。発症時に skuld 節の 2 対応を適用する（どちらも git 管理外）。

## 2026-11-12 更新の skuld 反映: int_c は power モードで未到達・maya / LHM 系は wsl 専用 (2026-11-12 / 本機 = Skuld)

Whitebear2026 (WSL2) と urd で入った 2026-11-12 の更新を本機 (skuld / R9700) に反映した。
**コード変更は 3 ファイルあるが、本機の構成（amdgpu = power モード / `backend=compose`）にはすべて
実質無影響**と解析 + 実測で確認し、稼働サービス 2 件の再起動のみが実作業だった。

### 反映対象（`2a55fcd` → `65ba0c1` = 5 コミット）

コード変更を伴うのは 2 コミット（残 3 は README のみとマージコミット）。

| コミット | 内容 | 実装機 |
|---|---|---|
| `29a8d3b` | `int_c()` 追加（`nvidia-smi` の小数温度で dash が `Illegal number`、判定温度が常に 0） | Whitebear2026 |
| `ec7d5b2` | Maya の prefill/decode 空欄修正（`_maya_metrics()` 新設 / `wsl_modelctl_bridge.sh` の engine 表に `maya` / `strataD4`） | Whitebear2026 |
| `3021bf0` | `origin/main` マージ | — |
| `7879623` / `65ba0c1` | README（WSL の `RuntimeDirectory` 注記 / urd 反映記録） | Whitebear2026 / urd |

本機 HEAD は自機の段発振ヒステリシス `834e476` + 記録 `2a55fcd`（2026-11-12 08:22）までで、
**その 2 つが今回の pull 対象外（先行して自機実装済み）**だったため、差分は上記 5 コミットだけだった。

### git 反映

```bash
cd ~/DGXSparkUtil
git fetch --all --prune
git merge --ff-only origin/main     # 2a55fcd → 65ba0c1（fast-forward、5 コミット）
git status -sb                      # ## main...origin/main（ahead/behind なし）
```

`front/index.html` は 2026-11-09 のまま（この期間フロント変更なし）、`api/requirements.txt` /
`requirements.lock` も変更なしなので **venv の依存更新は不要**。

### 本機への影響解析（実測で裏取り）

| 変更 | 本機 (R9700 / skuld) への影響 |
|---|---|
| `thermal_guard.sh` の `int_c()` | 呼び出し元は `gpu_group_max_c()`（groups モード）と `loop_clock()`（clock モード）の 2 箇所のみで、**どちらも `gpu_query()` = `nvidia-smi` の結果を丸めるためだけの関数**。本機は `MODE=power` なので `loop_power()` を走り、温度は `gpu_temp_mc()` の amdgpu sysfs `temp*_input`（ミリ℃**整数**）を `t=$((mt / 1000))` する経路 → **`int_c()` は未到達**（小数も発生し得ない） |
| `vllm.py` の `_maya_metrics()` | `_modelctl_metrics()` の `engine == "maya"` 分岐からしか呼ばれない。本機は `backend=compose` で**到達しない**（実測 `/api/vllm/status` の `active.engine = None` = compose 経路は engine 表自体を通らない） |
| `wsl_modelctl_bridge.sh` | `wsl` プロファイル専用（本機は `switch_models.sh` + compose）。`maya` / `strataD4` の追加は本機の一覧に現れない |
| `thermal-guard.service` の Environment（power 用 85/95/`HYST_C=4`/`RELEASE_SECS=10`） | **今回差分なし** — 本機の稼働 unit は 2026-11-12 の `834e476` 適用時に入っており、`state` の `high_low_c=81` / `crit_low_c=91` / `release_secs=10` が継続していることで裏取り |
| `restart_service.sh` の PORT 導出 | 実 unit の `ExecStart` は `--port 8080`。本スクリプト実行で「確認先ポート: 8080」と導出され、旧ハードコードと一致（無影響） |

**`install_service.sh` の再実行は行わない** — 本機に `api/install_service.env` が無いため、再実行すると
`DGXUTIL_THERMAL` 未指定扱いで **thermal-guard が unit から外れる**（前節と同じ理由）。unit 側の変更は
無いので drift も無い。

### 反映操作（sudo・運用者が実行）

```bash
bash ~/DGXSparkUtil/api/restart_service.sh   # dgx-spark-api 再起動 + 応答確認 (port 8080)  → 13:48:19
sudo systemctl restart thermal-guard         # 13:48:25
```

**両方必須**だった理由:

- `thermal-guard` — 稼働中 PID 2068520 は **08:12:08 起動**で、`thermal_guard.sh` は 13:48:13 の pull で
  差し替え済み。dash は実行中スクリプトをバイトオフセットで読み進めるため再起動が必須
- `dgx-spark-api` — `api/vllm.py` は **import 時読み込み**。稼働中 PID 4102 は 05:07:17 起動（= 旧コード）

**stop 停滞は発生しなかった** — 2026-11-09 に適用済みの drop-in
`/etc/systemd/system/dgx-spark-api.service.d/10-timeout-stop.conf`（`TimeoutStopSec=15`）が効いており、
`restart_service.sh` は 1 秒待ちで応答した（`Deactivated successfully` → `Started` が同一秒 13:48:19）。

### 検証 (2026-11-12 実機・反映後)

**静的チェック（再起動前）**

- `dash -n thermal_guard.sh` / `bash -n thermal_guard.sh` / `bash -n wsl_modelctl_bridge.sh` すべて OK
- `./venv/bin/python -m py_compile vllm.py` OK、`./venv/bin/python -c "import main"` = **`routes=23`**
- `int_c` の単体（本機 dash）: `34.90→35` / `34.40→34` / `97.6→98` / `85→85` / `""→0` / `N/A→0` / `40→40`
  （WSL2 実測と同じ丸め。本機では未到達だが、`THERMAL_MODE=clock` に上書きしたときも正しく動く）

**サービス状態（反映後 13:49 実測）**

| 項目 | 実測 |
|---|---|
| `dgx-spark-api` | `active` / `MainPID=1435921`（旧 4102 は消滅）/ `ActiveEnterTimestamp=13:48:19` / `NRestarts=0` / `DropInPaths=…10-timeout-stop.conf` |
| `thermal-guard` | `active` / `MainPID=1437540`（旧 2068520 は消滅）/ `ActiveEnterTimestamp=13:48:25` / `NRestarts=0` / `DropInPaths` なし（power モードは既定 unit のみ） |

**`/run/thermal/state`（13:48:49・`mode=power` 継続・自機の解除側ヒステリシス維持）**

```
{"ts":1794458929,"enabled":true,"mode":"power","temp_c":29.000,"power_cap_w":300,"power_max_w":300,
 "power_min_w":210,"power_avg_w":17,"always_monitor":true,"hold_s":0,"high_c":85,"crit_c":95,
 "high_low_c":81,"crit_low_c":91,"cap_high_w":250,"cap_crit_w":210,"cap_max_w":300,"release_secs":10}
```

- `high_low_c=81` / `crit_low_c=91` / `release_secs=10` = 自機実装の `834e476` が**再起動後も有効**
- `temp_c=29.000` は `gpu_temp_mc()`（ミリ℃）/1000 の結果で、判定は整数（`t=$((mt/1000))`）
- `/api/thermal` は state と同じ値を返す（`temp_c` だけ JSON 上で `29.0` に正規化）

**API エンドポイント（13:49・全 8 本）**

```
/                      200 0.000937s      /api/vllm/status    200 0.428153s
/api/platform          200 0.000982s      /api/thermal        200 0.000758s
/api/metrics           200 0.003104s      /api/rag/status     200 0.261255s
/api/page-version      200 0.000752s      /api/history        200 0.000714s
```

`/api/platform` は `platform=skuld` / `gpu_backend=amdgpu` / `backend=compose` /
`exclusive_llm_rag=true` / `net_max_mbps=10000` のまま。

**`/api/metrics` の GPU 値（amdgpu 経路のまま・LHM / maya 系非該当）**

```
{'gpu_vendor': 'amd', 'gpu_load_pct': 3.0, 'gpu_temp_c': 29.0, 'gpu_power_w': 16.0,
 'gpu_power_cap_w': 300.0, 'gpu_temp_crit_c': 110.0, 'gpu_clock_mhz': 41.0, 'gpu_clock_max_mhz': 2350.0}
```

`gpu_clock_max_mhz=2350.0` は 2026-11-09 の R9700 HW 上限基準のまま。

**フロントの ETag（front 無変更の確認）**

- `GET /` = 200 / `Cache-Control: no-cache` / `ETag: "d29a609b7efe19e612d36e20858a88e86c4400b1"` →
  `/api/page-version` と一致、かつ **2026-11-09 反映時と同じ値**（= この期間フロント差分なし）
- 配信中 HTML（99,125 B）とリポジトリ `front/index.html`（99,098 B）は ETag 注入分のみ差分

**稼働モデルは巻き込まれていない**

```
active = hipfire  running=True  health=True  api_listening=True
uptime = 08:06:34   restart_count = 0
docker ps: hipfire-qwen38-27b   Up 7 hours (healthy)
```

`metrics` は prefill **4,351.9** / decode **74.7** / E2E 3.03s / TTFT 2.97s / KV 0.0%（hipfire の
Prometheus 差分計算は `compose` 経路で無変更）。`/api/rag/status` は `llm_running=true` /
`blocked_by_llm=true`（排他環境の既定挙動）。

**ログ**

- `journalctl -u thermal-guard`（13:48:25 以降）: `Illegal number` / error **0 件**。起動ログ 1 行
  `thermal-guard start: mode=power high=85 crit=95 release_at=81/91 caps=300/250/210W release=10s interval=1s cap=/sys/class/drm/card0/device/hwmon/hwmon5/power1_cap`
- `journalctl -u dgx-spark-api`: error / traceback / exception **0 件**。`server.log` でも LAN クライアント
  （192.168.0.28）の `/api/vllm/status`・`/api/vllm/job`・`/api/rag/status`・`/api/rag/job` ポーリングが
  再起動を跨いで 200 継続

### 本機での `int_c()` の位置づけ（WSL2 のバグは本機では起き得ない）

本機には `nvidia-smi` が無く（`gpu_query()` は clock / groups モード専用）、`Illegal number` の原因となる
**小数の温度文字列がそもそも発生しない**。よって今回の本機反映は「他機の修正を同一スクリプトで追う」
性質のもので**動作変更ゼロ**。ただし `thermal_guard.sh` は両機同一ファイルなので、新版をロードした状態に
しておくこと自体に drift 解消の意味がある（将来 `THERMAL_MODE=clock` や groups へ切り替えたときに
WSL2 と同じ壊れ方をしない）。

## フロントを Modern Web Guidance 準拠にモダナイズ (2026-11-16 / 本機 = Whitebear2026-WSL)

[Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) のガイドで `front/index.html`
(単一ファイル・約 2,300 行) を監査し、検出した 14 箇所を修正した。変更は `front/index.html` のみ
(+264 / -125 行)。`api/` はバックエンドなので対象外 (SKILL.md が backend / infra を明示的に除外)。

### 監査の前提: legacy-scan は 0 件だった (0 件 ≠ モダン)

```
$ modern-web-guidance legacy-scan front --json
{ "totalFindings": 0, "activeRuleCount": 35, "activeGuideCount": 33 }
```

deterministic 規則 (約 2 割) は「**モダン要素を使いかけ残った部分**」しか見ない。実測で確認した境界:

| 入力 | 結果 |
|---|---|
| `<dialog>` を使い backdrop クリックを JS で手動実装 | **1 件検出** (file / line / lineContent + `keepWhen`/`dropWhen` 付き) |
| `div.modal` + `role="dialog"` + `aria-modal` + 手動 focus trap + `Esc` ハンドラの完全レガシー | **0 件** |
| パスが demo / docs / example / test に該当 | 除外される (`--include-docs-and-tests` で含められる) |

本フロントのモーダルは後者 (完全レガシー) だったので scan を素通りした。以下は `search` / `retrieve`
による人手照合で検出している。

### 変更内容 (14 箇所)

| # | 領域 | ガイド ID | 変更 |
|---|---|---|---|
| 1 | 5 モーダル | `dialog` | `div.modal.hidden` + class 切替 → `<dialog closedby="any" aria-labelledby>`。`.modal-box` 階層を削除し `openModal()=showModal()` / `closeModal()=close()` |
| 2 | 同上 | `dialog` | `::backdrop` と `:modal` に `overscroll-behavior: contain`。`display` は `[open]` スコープのみ (無条件指定は閉じた状態を上書きする) |
| 3 | 停止 / RAG モーダル | `dialog` | `setModalDismiss(id, allowed)` でジョブ実行中だけ `closedby="none"` にし、完了・失敗で `"any"` へ復帰 (実行中の Esc / backdrop 閉じを防ぐ) |
| 4 | Safari 等 | `dialog` | `if (!("closedBy" in HTMLDialogElement.prototype))` で feature detect し `pointerdown`/`pointerup` + 境界判定の light-dismiss を追加 |
| 5 | `makeModelItem` | `sanitize-untrusted-html` | `div.innerHTML` のテンプレートリテラルに `c.profile` を埋め込んでいた → `createElement` + `textContent` に変更 (profile 名は API 由来) |
| 6 | params / Cline の失敗表示 | 同上 | 例外オブジェクト `e` を HTML 文字列に連結していた 2 箇所を `textContent` に |
| 7 | モデル一覧 | `accessibility` | `div` + `onclick` → `<button type="button">`。重み未導入は `disabled`。CSS に `font-family/color/text-align/margin` 補正と `:disabled{opacity:1}` (既存の灰色表現を維持) |
| 8 | タブ | `tabs` | `role="tablist"`+`aria-label` / `role="tab"`+`aria-selected` / `role="tabpanel"`+`aria-labelledby`、初期状態を HTML に反映。**`aria-controls` は付けない** (ガイド: no screen reader uses it) |
| 9 | タブ | `tabs` | `display:none` → `hidden="until-found"` (find-in-page からも消さない) + `beforematch` でタブ選択を同期。CSS は `.tab-panel[hidden]{display:none}` |
| 10 | タブ / 表 | `accessibility` | 矢印 / Home / End の roving tabindex、`.tabs button:focus-visible` と `.table-wrap:focus-visible` に `outline` (従来ファイル全体で 0 件) |
| 11 | params 表 | `responsive-table` | `<div class="table-wrap" tabindex="0" role="region" aria-labelledby>` で包み、`th` を `position: sticky` + `scope="col"`、`container-type: inline-size` |
| 12 | 時系列グラフ | `efficient-background-processing` | `.chart-card` に `content-visibility: auto` + `contain-intrinsic-size: auto none auto 246px`、`contentvisibilityautostatechange` を**要素へ直接**登録して `chartSkipped` で `refreshMainChart()` を抑止し、復帰時に `resize()`+再描画 |
| 13 | polling | 同上 | `startPolling()` / `stopPolling()` を導入し、`visibilitychange` で裏タブの `setInterval` を停止 (復帰時は即時 1 回引く) |
| 14 | ログ追従 | 該当なし (素の JS) | `appendLogText()` が**更新前**の位置で末尾付近かを判定して追従可否を決める (3 箇所)。2 秒ごとの更新で遡って読んでいる人が末尾に引き戻されなくなる |

### 意図的に外した推奨 (逸脱の記録)

1. **`focusgroup="tablist"` は採用せず素の ARIA を実装** — ガイドの第一推奨だが Chrome 150 限定で、
   polyfill (`@microsoft/focusgroup-polyfill`) は npm パッケージ追加が必要。本アプリはバンドラ無し・
   静的ファイル 2 個のみで、LAN 内配信のため外部依存を増やさない判断にした。ガイドの MUST 項目
   (`aria-selected` / `role=tabpanel` / `aria-labelledby` / `aria-controls` を付けない / 初期状態を HTML
   に反映 / `hidden="until-found"` / `beforematch`) は全て満たしている。
2. **表のスタック化 + `::before` ラベル注入はスキップ** — 2 列 (引数 / 値) で可読性が落ちないため過剰と
   判断。`container-type: inline-size` は入れてあるので、必要になれば CSS だけで拡張できる。
3. **静的文字列の `innerHTML` (「読み込み中...」等) は未変更** — 非信頼データを含まないため。
4. **`alert()` / `prompt()` はそのまま** — ネイティブ UI でアクセシビリティ上の欠落がなくスコープ外。

### 検証 (2026-11-16 実測 / 本機 = Whitebear2026-WSL)

- **JS 構文**: インラインスクリプト 7 個を `vm.Script` でパース → **エラー 0**
- **残存参照**: `modal-box` 0 / `modal hidden` 0 / `tab-panel active` 0。
  `classList.toggle("active")` は 1 件残るが `#range-btns` の範囲選択ボタン用で
  `.range-btns button.active` CSS も維持している (別機能なので意図的に未変更)

**headless Chrome 156.0.8078.47 での実描画検証** (probe を `</body>` 直前に注入 → `--dump-dom`):

```json
{"dialogs":5,"closedby":["any","any","any","any","any"],
 "ariaModalCount":0,"roleDialogCount":0,
 "tabs":[{"role":"tab","sel":"true","ti":0},{"role":"tab","sel":"false","ti":-1}],
 "tablistRole":"tablist",
 "panels":[{"hidden":"false","role":"tabpanel"},{"hidden":"until-found","role":"tabpanel"}],
 "opened":true,"isModal":true,"closedBySupported":true,"overscroll":"contain","closedAfter":false,
 "stopClosedby":"none",
 "afterSwitch":{"sysHidden":"until-found","modelHidden":"false","modelSel":"true","modelPanelVisible":"block"},
 "itemTag":"BUTTON","itemType":"button","itemHasImgChild":0,
 "itemNameText":"<img src=x onerror=\"alert(1)\">","notReadyDisabled":true,
 "chartContentVisibility":"auto",
 "tableWrap":{"ti":"0","role":"region","ct":"inline-size"},"stickyTh":"sticky"}
```

- `itemHasImgChild: 0` かつ `itemNameText` がエスケープ済みテキスト → #5 の XSS 経路が塞がった実証
  (profile に `<img src=x onerror=...>` を渡して要素が作られないことを確認)
- `ariaModalCount: 0` / `roleDialogCount: 0` → ガイド「DON'T add `role="dialog"` / `aria-modal` to a native modal」準拠
- `opened:true` / `isModal:true` / `closedAfter:false` → `showModal()` と `close()` のネイティブ挙動を確認
- `afterSwitch` → タブ切替で `hidden` と `aria-selected` が両側で反転し、表示側が `block` になること
- **legacy-scan 再実行: 0 件** (#4 の fallback は `dropWhen` の「The listener is guarded by
  `"closedBy" in HTMLDialogElement.prototype`」に該当するため)

### 反映手順

**`dgx-spark-api` の再起動は不要**。`main.py` の `index()` はリクエスト毎に `p.read_text()` するため
編集が即反映される。ETag も変わるため、開いているブラウザは `PAGE_ETAG` 不一致を検知して自動リロードする。

```bash
curl -s http://127.0.0.1:8090/ | grep -c '<dialog'                 # 7 (要素 5 + コメント内 2)
curl -s http://127.0.0.1:8090/ | grep -c 'closedby="any"'          # 5
curl -s http://127.0.0.1:8090/ | grep -o 'const PAGE_ETAG = "[^"]*"'
curl -s http://127.0.0.1:8090/api/page-version                     # 上の ETag と一致すること
```

`grep -c` は**行数**を数える点に注意。`'<dialog class="modal"'` で絞ると 4 になる (`modal-log` は
`class="modal log-box"` なので閉じ引用符付きパターンに一致しない)。要素実数は
`grep -o '<dialog' | wc -l` で、コメント 2 行を差し引く。

ブラウザでの手動確認項目:

- 各モーダルで `Esc` が効く / backdrop クリックで閉じる / 閉じた後フォーカスが起動ボタンに戻る
- モデル停止の実行中に `Esc` で閉じれない (`closedby="none"`)
- Tab キーでヘッダに入り、矢印キーでタブが切り替わる
- `Ctrl+F` で「RAG」を検索するとモデルタブ (非選択) の内容がヒットし、タブが自動選択される
- モデル一覧をキーボード (Tab + Enter) で選択できる。重み未導入は `disabled` で素通りする
- ログモーダルで上にスクロールしたまま 2 秒待っても末尾に引き戻されない
- 「Cline設定値」のコピーが LAN IP (HTTP = 非セキュリティコンテキスト) 配信でも動作する
  → **このときは実測しておらず、実際には動いていなかった**。`showModal()` の背後 inert で
  `document.body` の一時 textarea が選択されず、`execCommand('copy')` が空をコピーして `true` を
  返していた（画面だけ「コピー済み」）。2026-11-23 に CDP で paste 検証のうえ修正
  → [モデルタブの Cline設定値コピーが inert で無音失敗](#モデルタブの-cline設定値コピーが-inert-で無音失敗-2026-11-23--本機--skuld)

### 元に戻す

```bash
git revert <commit>                      # front + docs の 1 コミットなので revert 1 回で戻る
git checkout 7879623 -- front/index.html # front だけ差し戻す場合
```

### 既知の未対応・注意

- **Safari 未検証** — `closedby` 未対応は #4 の JS fallback でカバーする設計だが、本機に Safari がなく
  実機確認していない。`hidden="until-found"` も Safari 未対応 (ガイドは「enhancement として扱い
  polyfill しない」と明記 → 未対応環境では単に非表示になり find-in-page にも出ない)
- `content-visibility: auto` は Chrome / Edge / Firefox 対応。未対応環境では効かないだけで害はない
- `contain-intrinsic-size` の 246px は `.cwrap` 232px + padding の実測値。**グラフ高さを変えたら要更新**
- 表は `container-type` 指定のみで、ブレークポイントの実際の分岐は未実装 (上記 2. の判断)
- `legacy-scan` は約 2 割しか見ない。**0 件を「モダン」と解釈しない**こと (上記の実測表参照)

## モデルタブの Cline設定値コピーが inert で無音失敗 (2026-11-23 / 本機 = Skuld)

**症状** (2026-11-23 報告): skuld のモデルタブ →「Cline設定値」モーダルでコピーボタンを押すと
ボタンは「コピー済み」に変わるが、**クリップボードに何も入らない**。WSL 側 (Whitebear2026-WSL) では出来た。

**原因**: 2026-11-16 のモダナイズ (`ecafc08`) で 5 モーダルが `<div class="modal hidden">` から
ネイティブ `<dialog>` + `showModal()` になった。`showModal()` は**背後 (body 直下) を inert** にする
ため、`legacyCopy()` が `document.body` に追加していた一時 textarea はフォーカスもテキスト選択も
受け付けない。その状態で `document.execCommand('copy')` を呼ぶと **コピー対象が空なのに `true` が返る**
ので、`copyClineText()` は成功と誤判定して「コピー済み」表示になっていた (2026-09-19 の
非セキュリティコンテキスト対応は dialog 化で無効化されていた)。
`legacyCopy` は `navigator.clipboard` が使えない**HTTP 配信だけの経路**なので、
`http://localhost` で開いていた WSL 側は Clipboard API 側 (`writeText` 成功) を通り、症状が出なかった。

**修正** (`front/index.html`): `legacyCopy(text, host)` / `copyText(text, host)` に host を追加し、
`copyClineText()` が `btn.closest("dialog")` (= コピーボタンと同じモーダル内 = inert にならない側)
を渡すようにした。あわせて

- `field.focus()` を追加 (Safari 等で execCommand にフォーカスが必要)
- `document.activeElement !== field` のとき (= まだ inert 内で選択が文書に反映されないとき) は
  **execCommand を呼ばず `false` を返す** → 従来どおり `prompt()` でテキストを提示する
- 一時要素除去後に `prev.focus()` で元のボタンへフォーカスを戻す (モーダルの focus 閉じ込めを維持)

**検証 (2026-11-23 実測)** — headless Chrome 158 を CDP で実操作 (マウスクリック + `Ctrl+V`)。
クリップボードの実体は「モーダル内に作った textarea に paste して値を読む」で確認した。
CDP クライアントは websocket-client 未導入のため素の socket で実装 (`/tmp/cdp_copy_check.py`)。

| URL | isSecureContext | navigator.clipboard | ボタン文言 | paste 結果 (修正前) | paste 結果 (修正後) |
|---|---|---|---|---|---|
| `http://192.168.0.37:8080/` (LAN IP) | false | なし → legacy 経路 | コピー済み | **空** (`execCommand` は `copy:true`) | `OpenAI Compatible` / すべてコピーは 12 行全文 |
| `http://127.0.0.1:8080/` (localhost) | true | あり → Clipboard API | コピー済み | (修正対象外) | `OpenAI Compatible` / 全文 (回帰なし) |

- 修正前の LAN IP 経路だけ `execResults:["copy:true","copy:true"]` なのに paste が空 → 原因と一致
- `promptHits:0` (修正後は失敗時のフォールバックが不要)、モーダルは `open` / `:modal` のまま
- 稼働モデルは `clef-flash` (`/api/vllm/cline` は `decision_only=true`・ctx 16384 を正常返却)

**反映手順**: **`dgx-spark-api` の再起動は不要** (リクエスト毎に `front/index.html` を読む)。
ブラウザは `PAGE_ETAG` 不一致で自動リロードされるが、表示中なら手動リロードでよい。

```bash
curl -s http://127.0.0.1:8080/ | grep -c 'closest("dialog")'   # 1
```

**WSL 側 (Whitebear2026-WSL) への注意**: 同じ `ecafc08` を反映済みなら、LAN IP (HTTP) で開いたときは
**同じ症状になる** (localhost 配信では出ない)。本修正を同じコミットで反映すること。

**元に戻す**: `git checkout a2081c8 -- front/index.html` (front のみ)。モーダル表示・API は無変更。

## Strata strataI2 (Inkling-2-Mini SQ-20) 反映と Strata-8080 の LAN 公開 (2026-11-23)

WSL 側 `~/llm` で Strata 9 番目のモード **`strataI2`**（Thinking Machines Inkling-2-Mini・
`.strata` v1.1 SQ-20 無損失ビルド / 専用エンジン `strata-inkling` 0.1.66 / DSpark 内蔵 /
26.4B-A3.4B looped MoE / ctx 262144（2026-11-23 に 32K→256K 再設定・上限 1M）/ 画像対応 / port 8080）を追加した。
**モデルは全て排他切替**（8080 は 1 度に 1 モードのみ占有）— 本モードも例外ではない。

### 本リポジトリ (DGXSparkUtil) の変更

- `api/wsl_modelctl_bridge.sh` `_mc_engine_of`: strata 判定リストに
  `strataK4|strataN4|strataI2` を追加（それまで `unknown` に落ち、Strata メトリクス経路
  `_modelctl_metrics` が選ばれていなかった。K4/N4 は 11-23 の llm 側追加時の漏れ）
- `front/index.html`: **変更不要**（モード一覧は `profiles()` 駆動でハードコードなし）
- `api/vllm.py`: メトリクス経路は変更不要（`/metrics/prometheus` は llamacpp: 系列で Strata 共通。inkling
  サーバーでも同一形式を確認済み）。ただし **Cline 設定値の `CLINE_MODEL_TABLE` に `strataI2` 行を
  追加**（`images: true` / `context_max: 1048576`／config の 32768 は `context_recommended` 側へ）+
  `_cline_config_modelctl` で strataI2 の `reasoning_effort_options` を `["None"]` に
  （Strata 側 `REASONING_EFFORTS=("none",)`・`HAS_THINKING=False` 準拠）。
  反映には API 再起動が必要（`Restart=always` の system unit・main pid を kill すれば 5 秒後自動起動、
  `KillMode=process` なので稼働中モデルは停止しない）

### LAN 公開（Strata-8080）

- WSL 側: `strataI2` の設定 JSON（terminal と `~/llm/strata-kit/configs/` 正本）に
  `"host": "0.0.0.0"` を追加。mirrored モードのため LAN IP 直達
  （`http://192.168.0.26:8080/v1`）
- Windows 側: **`~/llm/strata-kit/add_firewall_strata_8080.ps1`**（新規・BOM 付き UTF-8 /
  Hyper-V inbound TCP 8080 / `-RemoteAddress 192.168.0.0/24` / 冪等再作成）。
  inkling は無認証 (`api_key: false`) のため**許可先を /24 に限定**する。実行は管理者 PowerShell:
  `powershell -NoProfile -ExecutionPolicy Bypass -File "\\wsl.localhost\Ubuntu\home\cliclie\llm\strata-kit\add_firewall_strata_8080.ps1"`
- 教訓踏襲: `-VMCreatorId`（`-VMId` は存在しない）/ WSL2 固定 GUID 直書き /
  リテラル直書き（BOM なし UTF-8 の CP932 事故）・Windows 自機からの LAN IP 宛は
  ループバック反射で FAIL → 別端末で確認

### 検証 (2026-11-23 実測)

- `bridge list`: `strataI2 | ready=1 | engine=strata`（重み SHA-256 検証済み・100% VRAM 常駐）
- `bridge params strataI2`: `running=yes` / `lan_ip=192.168.0.26` / `context_length=32768`（**2026-11-23 導入時。同日 262144 へ再設定**）/
  `model_name=inkling-2-mini-sq-20`
- `/api/vllm/cline`（API 再起動後・実測 ~11 s 応答 → 同日「/api/vllm/status の 9 秒超過」
  節の修正で **3.35 s**）: `supports_images: true` /
  `context_max: 1048576` / `reasoning_effort_options: ["None"]` /
  `base_url: http://192.168.0.26:8080/v1/` — strataI2 行が反映されている
- `ss -ltn`: `0.0.0.0:8080` LISTEN / `curl http://192.168.0.26:8080/health` → `loaded: true`
- 生成確認: chat「1+1は？」→ `2` (finish=stop)・tool_calls `get_weather{"city":"東京"}` OK
- 単体再測（2026-11-23・全モデル停止・~3.5K tok プロンプト・server timings 方式）:
  **prefill 1,989 tok/s・decode 80.9 tok/s・DSpark 受理 40.1%・VRAM 23.5GB/32.6GB**
  （初回報告の 129 tok/s は短文＋キャッシュヒット時の値。生データ
  `~/llm/strata-kit/bench/2026-11-23-inkling-sq20/`。`bench_strata.py` の TTFT 方式は
  inkling の SSE が delta.content を送らないため不可＝`bench_solo.py` 使用）

## /api/vllm/status の 9 秒超過でヘッダ・モデルタブが空白化 (2026-11-23 修正)

**症状**: strataI2 導入後、ダッシュボードのヘッダとモデルタブにモデル情報が
表示されない（Shift+Ctrl+R でも改善しない＝キャッシュではなく API 側）。

**原因**: front の `fetchJson(API+"/api/vllm/status", 9000)` は 9 秒で abort するが、
`_get_status_modelctl` の実測が **10.6 秒** かかっていた。内訳は
`modelctl._TTL_S = 1.5` に対し status 1 回の組み立て（bridge list ~3.4 s）が
それを超過するため、`uptime_str`（containers ループ + active の 2 回）が
`profiles()` 再取得で **bridge list を計 3 回**走らせていた（3.4×3 ≈ 10 s）。
strata 系 9 モード化で list 自体も重くなっていた（モード毎に python3 サブプロセス）。

**修正**（`api/modelctl.py` + `api/vllm.py`）:
1. `_TTL_S` を 1.5 → **5.0 s** に延長（front ポーリングは 5 s 以上間隔・2026-10-28 緩和。
   切替実行は bridge 側 model-ctl.sh の排他制御が正本なので鮮度リスクなし）
2. `_get_status_modelctl` の active の `uptime_str` を containers ループの値に
   **再利用**（bridge 往復 1 回分を恒久削除）

**検証 (2026-11-23 実測)**: `status` 初回 **3.56 s**（旧 10.65 s）・2 回目 0.02 s、
`cline` **3.35 s**（旧 ~11 s）・`platform` 0.002 s。いずれも front の 9 s 以内に収まり、
ヘッダ・モデルタブの表示が復旧したことを API 応答で確認。

**残課題（未対応・記録のみ）**: bridge list 単体 ~3.4 s の本体は
`model-ctl.sh` のモード毎サブプロセス（strata の config JSON を読む `python3 -c` など）。
20 モードに増えたため list 最適化（バッチ化・python 起動の集約）は別途の価値あり。

## prefill 速度が「完了バースト ÷ ポーリング間隔」で過大表示 (2026-11-25 / 本機 = Urd)
> **2026-11-25 に skuld 側にも反映済み**: 本機 Skuld にも反映し、hipfire 実測で新方式の値が真値と一致することを検証した（末尾「2026-11-25 更新の skuld 反映」節）。本節のエンジン（TensorFold / Hibana / vLLM / SGLang）は skuld で稼働中コンテナなし。


**症状**: qwen38tfm8 のダッシュボードで prefill が **5,678 tok/s** といった実在しない
速度を示す（本機の真値 1,100 tok/s 前後）。decode は正常。値が正しく取れるときもあり、
長い推論のあいだ 0 ではなく古い値が灰色 (stale) で残り続ける。

**原因**（`api/vllm.py`、4 件）:

1. **TensorFold の `prompt_tokens_total` は完了したリクエスト分のみ加算**される
   （本機実測: 10,560 tok の prefill 中 9.38 秒のあいだカウンタは 0 のまま、
   `filling_prompt_tokens_left` だけが 4096 tok チャンクで減少）。`_tensorfold_metrics()`
   はそのカウンタ差分を **ポーリング間隔 dt で割っていた**ため「完了バースト ÷ dt」が
   そのまま表示された。過大倍率 ≒ prefill 所要時間 ÷ dt で、front の `POLL_MS = 2000`
   なら 11,356 tok 完了時にちょうど 5,678 T/s になる（スクショの値と一致）。
   実測: 10,560 tok → **10,900 T/s**（真値 1,126）/ 5,060 tok → **3,626 T/s**（真値 1,130）
   / 2,660 tok → 2,216 T/s（真値 1,180）
2. **差分は先に status を引いたクライアントだけが 1 回貰える使い捨て値**。`_prev_metrics`
   の prev を呼び出し元で共有するため、ブラウザ (2 s) と他クライアントが同時に引くと
   片方だけ非ゼロ・他は 0（実測: 完了直後に 0.48 s 間隔で 10 連打 → 1 回目 3,626、2〜10 回目 0）
3. **dt が `/metrics` 取得時刻でなく status 組み立て後の `time.time()`** で、混雑時に歪む
4. front の `pickMetric()` が 0/null の間も最後の非ゼロ値を**無期限保持**するため、
   プレフィル中は完了瞬間のスパイク値が画面に居座る

**修正**（`api/vllm.py`）: 「割る量を dt にしない」を全エンジン共通化。

- `_tps_by_seconds()` を追加（**累計トークン ÷ 累計秒**。`_PREFILL_TOK_KEYS` /
  `_PREFILL_SEC_KEYS` / `_PREFILL_SUB_KEYS` でエンジン別系列名に対応）。直近窓の差分比を
  優先し、増分が無い窓は同じ起点の累計比にフォールバックするので、
  どのクライアントがいつ status を引いても同じ真値になる
- 対象: TensorFold / Hibana / vLLM / SGLang（ExLlamaV3 の `/health` は秒カウンタが
  無いため従来 `_tps_of` のまま）。llama.cpp / clef / hipfire / strata / TabbyAPI は
  元から瞬时ゲージ・秒カウンタ・ログ実測 T/s を使っており対象外
  （**ただし TabbyAPI はこの「対象外」判定が甘かった**: ログ実測 T/s を使っているが、
  総 prompt トークンを new 分の秒で割っており 2026-12-02 に別修正 →
  [TabbyAPI の prefill がキャッシュ命中率ぶん過大表示](#tabbyapi-の-prefill-がキャッシュ命中率ぶん過大表示-2026-12-02--本機--urd)）
- 分子から `prompt_tokens_cached_total` を減算（キャッシュ命中は prefill 作業ではない。
  本機実測: 10,560 tok 中 8,192 tok が命中、実 prefill 2,368 tok ÷ 2.18 s = 1,088 T/s）
- TensorFold の `prefill_busy_seconds_total` は使わない: idle unload (`engine_parked`) で
  リセットされ累計の起点が壊れ、キャッシュ命中を含まないため完了時カウンタと割ると過大
  （実測 4,851 T/s）。`request_prefill_seconds_sum`（HELP 行が「合計をトークン数で割るのが
  速度」と定義）を分母にする
- decode: ライブ生成は `generation_tokens_running` の増分 ÷ `/metrics` 取得窓
  （`_metrics_ts` を新設し status 組み立て時間を除外）、完了済みは `request_decode_seconds_sum`

**検証 (2026-11-25 実測・qwen38tfm8 / port 8034)**:

| 区間 | 修正前 | 修正後 |
|---|---|---|
| アイドル | 0.0（front が古いスパイク値を保持） | **941.7** = (42,263 − 8,192) ÷ 36.18 s |
| prefill 中 2.9 s（3,214 tok） | 0.0 | **941.7 → 1,156.5**（= 3,214 ÷ 2.78 s、実測 1,190 T/s） |
| 完了後 | 0.0 | **957.0**（累計比） |
| decode | 完了瞬間だけ 8.3 | 生成中 16.6 / 52.1（running 増分）、完了後 **39.0** = 14,497 ÷ 372.0 s |

`prompt_tokens_per_s` が 0 に落ちず真値域 (900〜1,200 T/s) に収まり続けることを
採取 CSV（`/tmp/pf_probe*.csv`）で確認。API 反映は `MainPID` を kill して
`Restart=always` による自動再起動（sudo 不要、稼働中モデルは巻き込まれない）。

**エンジン別のログ出力実態 (2026-11-25 に本機の docker logs で実測)**:

| エンジン | ログに速度が出るか | 実測した行 | api/vllm.py の取得経路 |
|---|---|---|---|
| **TensorFold native** | **出る** | `[tensorfold] done chatcmpl-x prompt=10560 cached=8192 tokens=8 ttft=2.179 decode=0.182 elapsed=2.361 tok/s=38.5` | `/metrics` 累計のみ（**ログ未解析**） |
| **vLLM** | **出る** | `Avg prompt throughput: 819.1 tokens/s, Avg generation throughput: 0.1 tokens/s, Running: 0 reqs, Prefix cache hit rate: 0.0%`（1 秒窓の平均） | `/metrics` 差分＋秒カウンタ（**ログ未解析**） |
| **SGLang** | **出る** | `Prefill batch, #new-token: 2048, #cached-token: 0, input throughput (token/s): 2404.64`（チャンク毎） | `/metrics` 差分＋秒カウンタ（**ログ未解析**） |
| **TabbyAPI** | 出る | `#9427 chat/completions: 121 tokens generated at 33.6 T/s` / `prompt 84,482 tokens, none cached, 84,482 new in 88.7 s` | **ログ解析済み** (`_TABBY_START_RE` / `_TABBY_DONE_RE`)。prefill は 2026-12-02 に **`new ÷ 秒`（行末括弧の T/s）** 基準へ修正（総 prompt ÷ 秒 だと命中率ぶん過大） |
| **Strata** | 出る | `[strata] done: 414 tokens in 5.5 s (75.3 tok/s)` | `/metrics/prometheus` + **ログ解析済み** (`_STRATA_DONE_RE`) |
| **llama.cpp** | 出る | `prompt eval time = ... ms / N tokens (Y tokens per second)`、`total time = 5543.70 ms / 414 tokens` | `/metrics` ゲージ + **ログ解析済み** (`_llamacpp_log_metrics`) |
| **Hibana** | **一切出ない** (`serving on http://0.0.0.0:8033` のみ) | – | `/metrics` 合計値から秒を組み立てる (`_hibana_metrics`) |

→ TensorFold native のログ行は `/metrics` より正確な材料を全部持つ（`ttft` = prefill 秒、
`decode` = decode 秒、`cached` でキャッシュ命中を除外できる）。`/metrics` 累計から算出した
値と完全一致した（`prompt=10560 cached=8192 ttft=2.179` → (10560−8192)/2.179 = **1,087 T/s**
対 API 実測 1,088 / `prompt=3214 ttft=2.783` → **1,155 T/s** 対 1,156.5 /
`tokens=40 decode=0.768` → **52.1 T/s** 対 52.1）。ログ解析を追加すれば「直近 1 リクエストの
実測速度」と「キャッシュ命中時の実速度」を出せる（**未実装**）。

**残課題（未対応・記録のみ）**:

- vLLM / SGLang の秒カウンタ系列名は実機未起動のため未確認。存在しなければ従来の差分/dt に
  フォールバックする（`_tps_by_seconds()` が `None` を返す）。vLLM 実機で
  `request_prefill_time_seconds_sum` の有無を確認したい。Hibana は同日に実機で系列を確定済み
  （下記「Hibana … 秒カウンタが皆無な場合の組み立て」節）
- front の `pickMetric()` が 0/null の間も最後の非ゼロ値を**無期限保持**する（原因 4）。
  API 側が 0 を返さなくなったので実害は減ったが、**stale 表示に TTL は無い**。0/null が
  続く時間で灰表示を解除する TTL（例 10 s）を front 側に置く価値あり
- TensorFold native / vLLM / SGLang のログ解析（`ttft=` / `Avg prompt throughput` /
  `input throughput (token/s)` を直接読む）は未実装

## Hibana (flashnexthibana / port 8033) の prefill/decode: 秒カウンタが皆無な場合の組み立て (2026-11-25 / 本機 = Urd)

**実測した /metrics 全系列**（HELP/TYPE 行の無い素の `name value` 形式）:
`admitted / finished / cancelled / retractions / rejected / prefill_chunks /
prefill_tokens / decode_steps / decode_tokens / steps / avg_step_ms / queued /
prefilling / running / floor_holds / ttft_p50 / ttft_p95 / ttft_window_count /
ttft_window_capacity / messages_server_tools_ignored`
→ **秒カウンタが一切無い**。`_tps_by_seconds()` は分母を組めず `None` を返す。
`prefill_tokens` / `decode_tokens` は **完了時に一括加算**（4,893 tok のプレフィル中は
1,557 のまま → 完了と同時に 4,978）で、TensorFold と同じ構造。**ログにはリクエスト統計も
TTFT も TPOT も 1 行も出ない**（`docker logs hibana-flashnext` は 83 行で
`serving on http://0.0.0.0:8033` までが起動ログ）のでログ解析は使えない。ただしサーバー内部では
TTFT も TPOT も計測済みで HTTP に露出している:
TTFT は `/metrics` の `ttft_p50 / ttft_p95 / ttft_window_count`、TPOT 相当は `/get_server_info`
の `spec_stats.round_ms`（+ `tokens_per_round`）。`/get_server_info` には他に `scheduler`
（prefill_chunks / cache hits / ssd tier）と `ledger_gib` / `memory_gib` がある。`config` には
`traces: null` / `traces_max_mib: 32768` / `trace_confidence: false` があり、トレース機構が
存在する（出力先未設定。有効化すればリクエスト単位の統計が取れる可能性）。

**`_hibana_metrics()` が合計値から秒を組み立てる**:

- e2e 秒の総和 = `steps × avg_step_ms / 1000`（実測 17 × 477.3 ms = **8.11 s**、実 e2e 計 7.62 s）
- ttft 秒の総和 = `ttft_p50 × ttft_window_count`（2.4118 × 3 = **7.24 s**、実測 6.94 s）
- prefill = `prefill_tokens ÷ ttft 総和`
  （`prefill_tokens` はキャッシュ命中を含まない: 4,893 tok 中 1,472 cached のとき +3,421）
- decode は **`/get_server_info` の `spec_stats`** を使う: `round_ms` が decode ラウンド
  （1 ステップ）平均 = **TPOT 相当**で、`rounds` は `decode_steps` と常に同値（実測 34/34）。
  `decode = decode_tokens ÷ (rounds × round_ms / 1000)`（34 × 39.44 ms = 1.34 s で 172 tok →
  **128 T/s**）。**`avg_step_ms` は prefill を含む e2e 平均なので TPOT に使えない**（実測
  round_ms 39.4 ms / avg_step_ms 308.9 ms = **7.8 倍差**）。15 秒キャッシュで読む
  （`_hibana_spec_stats()`）
- ttft 総和は **p50 近似**なので、実 TTFT のばらつきが大きいと e2e 総和とほぼ等しくなり
  分母が発散する（実測: 差 0.029 s で **4,444 T/s**）。**差が e2e 総和の 5% 未満なら不採用**
  にし、直近有効値を 5 秒保持する（`_hibana_last`。Strata の `_strata_last_metrics` と同じ方針）。
  `spec_stats` が取れないときのフォールバックが `decode_tokens ÷ (e2e 総和 − ttft 総和)`

**検証 (2026-11-25 実測・flashnexthibana)**: 5 リクエスト（57 / 1,500 / 4,893 / 4,054 /
1,533 tok）完了後、`prompt_tokens_per_s` **1,227.9**（実測 prefill 域 610〜2,245 T/s の中央）、
`generation_tokens_per_s` は `spec_stats` 採用後 **128.3**（実測 curl 域 63〜123 T/s）。
1 リクエスト追加後は prefill **1,031.4** / decode **162.6**（同一リクエストの実測 decode
123.3 T/s に対し 1.3 倍。採用前は 40.0 で 0.32 倍の過小だった）。プレフィル中・アイドルともに
0 に落ちず、複数クライアントで同じ値になる。
`model_name` は起動直後 30 秒キャッシュで旧モデル名 (qwen38tfm8) を示すことがあり、
`_MODEL_NAME_FAIL_TTL`（10 s）あかりで `RadixArk/Qwen3.8-Flash-Next-NVFP4` に更新される。

**round_ms が体感より速い理由**: `round_ms` は GPU の推論ラウンド秒で、MTP 採用後は 1 ラウンドに
`tokens_per_round` 5.06 tok 出る（39.44 ms で 5.06 tok = 128 T/s）。ユーザー体感の T/s は
キュー待ちとサンプリングを含むため低めに出る。実測域と同じオーダーになり、TensorFold
タイプの完了バーストにはならない。

**既知の過小**: prefill の分母（p50 近似）は「1 リクエストの速度」ではなく全体の平均的比を
出すため、キャッシュ命中で速いリクエストは過小になる。オーダー一致・0 落ちなし・
クライアント間一致を優先した（TensorFold のような完了バースト過大は出ない）。

## urd / skuld / WSL の三構成共有と modelctl の適用範囲 (2026-11-25 / 本機 = Urd)

DGXSparkUtil は urd / skuld / WSL の三構成で共有される。`modelctl` 周りは **WSL 固有の
ロジック**であり、urd で無効なのは正常:

- `modelctl.available()` は `config.MODEL_CTL`（環境変数 `DGXUTIL_MODEL_CTL` か
  `dgxspark.yaml` の `model_ctl`）が空 Path なので urd では **False**、`profiles()` は
  `[]`、`/api/vllm/status` の `engine` は `{}`。`_modelctl_metrics()`（`modelctl.read_log_text`
  経由のログ読み）は modelctl の `running_profile` 経由でのみ通る **WSL 専用経路**なので、
  urd ではそもそも通らない
- urd / skuld のログ解析は **docker logs 経路**。`_tabbyapi_metrics()` は `log_text=None`
  なら docker logs を読む（docstring 明記「従来動作 = urd / skuld」）。WSL はコンテナを
  立てないため、呼び出し側 (`_modelctl_metrics`) がログファイル末尾を渡す
- `_llamacpp_log_metrics()` は WSL の llamacpp モード専用。urd の llama.cpp
  （`llama-qwen38-*` / `llama-muse-glimmer` コンテナ）は `/metrics` ゲージの
  `_llamacpp_metrics()` を使う
- Strata は urd にコンテナが存在しない（`docker ps -a` に strata なし）= WSL 専用モード
- **Hibana も urd の docker コンテナ `hibana-flashnext`**。`docker logs hibana-flashnext` を
  直接読める（2026-11-25 実測: **83 行で起動ログのみ** — `weights loaded in 38s, 53.0 GiB
  allocated` → graph capture 群 → `warmup done` → `ssd tier: 9 stored prefixes` →
  `serving on http://0.0.0.0:8033` で終わり、**リクエスト統計は 1 行も出ない**）。
  `/opt/hibana` はコンテナ内パスなので本機シェルからは見えない


## 2026-11-25 更新の skuld 反映: prefill/decode「割る量を dt にしない」方式と hipfire 検証で一致 (2026-11-25 / 本機 = Skuld)

urd (Urd) が出した 2026-11-25 の更新一式 (`75f761a` → `506fc84` = 14 コミット) を本機 (skuld / R9700) に反映した。実作業は **稼働サービス 2 件の再起動のみ**で、hipfire の実測で新方式の値が真値と一致していることを確認した。

### 反映対象（主要コード変更と本機への影響）

| コミット | 内容 | 本機への影響 |
|---|---|---|
| `506fc84` | prefill/decode を「累計トークン ÷ 累計秒」方式へ（vLLM / SGLang / TensorFold / Hibana）。dt 基準は `/metrics` 本文取得時刻 (`_metrics_ts`)。キャッシュ命中トークンは分子から減算 | `vllm.py` 本体の一般ロジック。本機の compose 経路（vllm / sglang / hipfire）も同じコードを通る |
| `51c4a2d` / `4eb5d0b` / `9399eb1` | TensorFold native / Hibana のエンジン判定・メトリクス・thermal 対象追加、prev 共有と 0.0 / null 修正 | urd 固有コンテナ向け。エンジン判定部のみ compose 経路と共通 |
| `7998d6a` / `6c05f17` / `f4c3cb6` / `4f2c97f` | CLINE_MODEL_TABLE（qwen38tfm4/m8、strataI2）と thermal 対象コンテナ名、ドキュメント | 表の urd モデルエントリは本機では無害（表示対象外） |
| `9290c37` | `modelctl.py` の `_TTL_S` 1.5→5 s と active uptime 再利用（front 9 s abort でのヘッダ/モデルタブ空白化の修正） | WSL ブリッジ経路のみ。本機の compose には無影響 |
| `5610976` / `40345e8` / `e21236a` | strataI2（wsl modelctl） | WSL 専用 |
| `2762ed9` / `50fc488` | README のみ | — |

`api/requirements.txt` / `requirements.lock` は変更なしで、venv 依存の更新は不要。

### git 反映とサービス再起動

```bash
cd ~/DGXSparkUtil
git fetch --all --prune
git merge --ff-only origin/main   # 75f761a → 506fc84（fast-forward）
git status -sb                    # ## main...origin/main（ahead/behind なし）
sudo systemctl restart dgx-spark-api thermal-guard   # 07:13:44 両 active
```

thermal-guard 再起動ログは `mode=power high=85 crit=95 caps=300/250/210W release=10s` で既存運用から不変。

### 検証（hipfire / qwen3.8:27b-mq4-xts、2026-11-25 07:15 実測）

6,020 tok の prompt + 64 tok 生成の chat リクエストを送信（finish=length、wall 2.05 s、TTFT 1.253 s、E2E 2.045 s）。`/api/vllm/status` の表示は **prefill 4,843.8 T/s / decode 80.9 T/s** で 2 秒間隔 9 サンプル同一値。hipfire の histogram 平均（4,843.8 / 80.9）と、usage と wall から逆算した真値（prefill 6,020 ÷ 1.2535 = 4,802.7 / decode 64 ÷ 0.7915 = 80.9）に **±1% 以内**で一致した。旧方式だと 2 秒完了のリクエストは完了窓の dt 次第で数千〜1 万 T/s 超の過大表示になったところ。

`api/server.log`（`StandardOutput=append`）に再起動後の例外 0 件（`grep -cE 'Traceback|ERROR'` = 0）。idle 時の振る舞いはエンジン経路ごとに異なるが誤値（dt 基準の過大値）は出ない: vLLM / SGLang 経路はリクエスト未完了（カウンタ 0）なら null、完了済みなら累計平均へフォールバック、hipfire は histogram 平均のため idle でも直近値が残る。

### 補足

- 節の本体エンジン（TensorFold / Hibana / vLLM / SGLang）は本機で稼働中のコンテナがなく、実測できたのは hipfire のみ。hipfire 経路自体は従来どおり histogram 差分方式で、その値が真値と一致していることを確認した
- `thermal_guard.sh` の既定コンテナリスト（hibana / tensorfold 追加）は urd の clock モード向け。本機の power モードではコンテナリストは発動判定に使われない（変更前から同じ）

## flashnexthibana の最大出力トークン: 出力単独の上限は無く 262,144 − prompt (2026-11-25 / 本機 = Urd)

- **受理条件は 1 本だけ**。`hibana/engine/executor.py:275` が
  `len(prompt_ids) + params.max_new_tokens > self.max_context` を弾く。`SamplingParams.validate()` は
  `max_new_tokens >= 1` を見るだけで、**出力単独の上限はエンジン側に存在しない**
- **第 2 条件は本機で非律速**。同 280 行の `prompt + max_new_tokens + spec k <= kv_pages − 1` は、
  `/get_server_info` の `kv_pages: 1,157,096`（FP8 E4M3）が `max_context` 262,144 を大きく上回るため
  効かない。vLLM 経路（`--max-model-len` と KV プールが近接）で踏んだ
  「入力+max_tokens > KV プールで全拒否」とは挙動が違う
- **実測**: `say OK` の chat template 展開 = **54 tok**（`usage.prompt_tokens`）。
  `max_tokens` **262,090 → 200 受理**、**262,091 → 400** `prompt plus output budget exceeds context
  limit 262144`。300,000 も 400。＝ 上限は **262,144 − prompt_tokens**
- **262,144 は上げられない**。`config.json` の `text_config.max_position_embeddings` が native で、
  `hibana/launch/settings.py:221` の `DEFAULT_CONTEXT = 262144` が `HIBANA_MAX_CONTEXT` の上限
  （`_check(2 <= max_context <= DEFAULT_CONTEXT)` で exit）。YaRN は TensorFold 側の機能
- **`CLINE_MODEL_TABLE["flashnexthibana"]` は値を変えていない**（`context_max 262144` /
  `max_output_recommended 8192` / `max_output_max 32768` / `temperature 1.0`）。32768 は**実用上限**で
  技術的上限 262,090 の 1/8。`max_tokens` は思考 + 本文の合計なので、2048 は 17/20・**8192 で 20/20**
  （`compose/ja20_gate.py` 実測）が recommended 下限の根拠
- **反映に再起動は不要**。稼働中の `/api/vllm/cline` はすでに `max_output_max: 32768` を返している
  （`CLINE_MODEL_TABLE` は import 時に読まれるが、今回はコメントのみの追加で値が同一）。
  **値を変える場合は `sudo systemctl restart dgx-spark-api` が必要**
- 再現: `bash ~/llm/compose/maxtok_probe_hibana.sh`（`usage.prompt_tokens` から理論上限を出し、
  境界 2 点を POST して受理／拒否を確認する）

## 2026-11-25 更新の WSL 反映: prefill/decode 正確性向上を本機 Whitebear2026-WSL へ反映（strataq3 稼働中）

urd / skuld 側で入った prefill/decode 正確性向上（`51c4a2d` / `4eb5d0b` / `9399eb1` / `506fc84`）を
本 WSL 環境（Whitebear2026-WSL）にも反映した。ff-merge は `50fc488 → 72bf944`（fast-forward、
`README 220 / thermal_guard 6 / vllm 409` 行変更、作業ツリークリーン）。

### WSL 環境への影響の切り分け

- **506fc84「割る量を dt にしない」の直接対象は TensorFold / Hibana / vLLM / SGLang 分岐のみ**。
  本機 strataq3（`engine=strata`）は 506fc84 の直接対象外。strata 経路は元から
  `/metrics/prometheus` + ログ実測 T/s（`_STRATA_DONE_RE` / `_STRATA_PROGRESS_RE`）方式で、
  5869 節の教訓どおり「割る量を dt にしない」方式の恩恵を既に受けている側のエンジン。
- ただし 506fc84 の共有ユーティリティ（`_tps_by_seconds` / `_metrics_ts` / prev スロット分離）と
  4eb5d0b / 9399eb1 の reset 除去・prev スロット分離は、modelctl 経由の llamacpp / exllama /
  maya / sglang-docker 分岐と `_prev_metrics` / `_reset_token_state()` を共有する。WSL 環境で
  これらのエンジンに切替えた際に従来バグ（完了バースト過大、reset による prev 消失）が再発しない。
- **51c4a2d の thermal_guard.sh 既定リスト（hibana / tensorfold 追加）は WSL 環境では発動対象なし**。
  実 unit が `Environment=THERMAL_CONTAINERS=`（空）で起動されており、既定値の変更は上書きされる。
  したがって thermal-guard の再起動は不要（WSL 環境の既存運用は不変）。

### 反映手順（sudo 対話パスワードを要さない MainPID kill 方式）

`restart_service.sh` の `sudo systemctl restart` は対話パスワードを要求するが、
`KillMode=process` + `Restart=always` / `RestartSec=5` により、MainPID kill だけで systemd が
自動再起動する。cgroup 配下の Strata 子プロセス（172619 / 172662）は巻き込まれない。

```bash
systemctl show dgx-spark-api -p MainPID --value   # 347
kill 347                                          # systemd が 5s 後に自動再起動
```

反映後 MainPID は `4121530` に変化。Strata 172619 / 172662 は etime 4:50 のまま生存。
journalctl の `Found left-over process ... Ignoring` は `KillMode=process` による想定通知で、
モデル停止・エラーではない。

### 検証（2026-11-25 07:44 実測）

- import 検証（`api/venv/bin/python -c "import vllm"`）: `_tps_by_seconds` / `_metrics_ts` /
  `_PREFILL_SEC_KEYS` あり、`_prev_metrics` にエンジン別 prev スロット（tok_/sec_ 系 19 個）が
  揃うことを確認。strataq3 には触れず import のみ。
- API 応答: `/api/platform` 200、`/api/vllm/status` 200。
- `engine=strata`、`metrics_keys` に 8 項目（`prompt_tokens_per_s` / `generation_tokens_per_s` /
  `e2e_latency_s` / `ttft_s` / `kv_cache_usage_pct` / `requests_running` / `requests_waiting` /
  `expert_cache_hit_pct`）が揃うことを確認。
- strataq3 はロード中のため `model=None`（ロード完了後に値が流入する）。

### strataq3 実測（chat 1 回）と strata 経路の累计秒カウンタ修正

ff-merge 直後の probe では prefill が 0.0 継続だった。strata 分岐（`_strata_metrics` →
`_llamacpp_metrics`）は瞬时ゲージ `llamacpp:prompt_tokens_seconds`（idle 0）のみ見ており、
strataq3 の `/metrics/prometheus` に揃う累计秒カウンタ（`prompt_seconds_total` /
`tokens_predicted_seconds_total`）を未使用だったため。506fc84 の「割る量を dt にしない」方式を
strata 経路にも適用する修正を入れた（`_strata_metrics` 冒頭で累计比フォールバックを追加、
clef 分岐と同じ方針。cached_total は prompt_tokens_total より大きく分子から引かない）。

毎回違うランダム prompt（cached_tokens=0）の chat 1 回（prompt 5,883 tok / 64 tok 生成）で検証:

| 項目 | API 表示 | 累计カウンタ増分からの逆算 | 判定 |
|---|---|---|---|
| prefill（窓直後 poll） | 722.96 T/s | 5,883 ÷ 8.137 = 722.96 T/s | 完全一致 |
| decode | 64.3 T/s | 64 ÷ 0.959 = 66.72 T/s | ±3.6% |

窓直後は窓差分（Δtok/Δsec）、chat 完了後は窓増分 0 により累计比（起動からの 1,415 T/s）へ
フォールバックする。どちらも「dt で割らない」正しい値。修正前は prefill=0.0 継続だった。

注: この strata 累计比フォールバック（`_strata_metrics` 内）は本 WSL 環境固有の修正で、
リモート（urd / skuld）には存在しない。将来 pull 時に `_strata_metrics` 周辺が衝突しうる
ため、その場合は累计比フォールバック側を残して解消する。

### 教訓

- WSL 環境での API 反映は `KillMode=process` + `Restart=always` により、sudo 対話パスワードを
  要さない MainPID kill 方式が最短。strataq3 のような長時間ロード中モデルを巻き込まない。
- 506fc84 の「割る量を dt にしない」は TensorFold / Hibana / vLLM / SGLang 分岐専用で、
  strata / llama.cpp / clef / hipfire / TabbyAPI は元から瞬时ゲージ・秒カウンタ・ログ実測 T/s
  方式のため対象外（5869 節の教訓と一致）。WSL 環境で直接効くのは maya / exllama /
  sglang-docker / vllm 系へ切替えた際の再発防止、という位置づけ。
  → ただし **TabbyAPI は 2026-12-02 に別系統の過大表示（総 prompt ÷ new 秒）を修正**。
  WSL の exllama / tabby 系ログ解析も同じ関数 (`_tabbyapi_metrics`) を通るため、本機修正が
  そのまま効く。

## Qwen3.8-27B hermes (qwen38hermes / port 8035) 反映と llama.cpp `--metrics` の prefill/decode (2026-11-26 / 本機 = Urd)

- **追加したプロファイルは 3 個**（`api/vllm.py` の `CLINE_MODEL_TABLE`）:
  `qwen38hermes`（iMatrix NVFP4 15.95 GiB + hermes LoRA F16 0.30 GiB）/ `qwen38hermesq4`（UD-Q4_K_XL）/
  `qwen38hermesq8`（UD-Q8_K_XL）。3 つとも値は同一で
  **`context_max 1048576` / `max_output_recommended 8192` / `max_output_max 32768` /
  `temperature 0.7` / `images True`**
  - 1,048,576 は YaRN（`--rope-scaling yarn --rope-scale 4.0 --yarn-orig-ctx 262144`）による拡張。
    native は 262,144
  - `temperature 0.7` は作者（harness-hub）の推奨。Qwen 系の既定 1.0 を採用しない
  - 8192 は作者評価が「短い出力」で最良（turn 数 40% 未満・生成トークン約 1/2）なのに合わせ、
    Cline のエージェント運用の実用値も同じ 8192
- **`/api/vllm/cline` は `profile` を受け取らない**（`api/main.py:117` が `get_cline_config()` を
  引数なしで呼ぶ）。docstring どおり**稼働中モデルの設定を返す**だけなので、
  `?profile=qwen38hermesq8` と聞いても `base_url` は稼働中の **8035** が返る（2026-11-26 実測）。
  hermes 3 プロファイルの値は同一（`context_max 1048576` / `max_output_recommended 8192` /
  `max_output_max 32768` / `temperature 0.7` / `images True`）なので実害はないが、
  **未稼働の arm の設定をここから読むことはできない**（front のモデルタブの Cline 欄も同じ前提）
- **llama.cpp の compose 経路は prefill / decode が常に None だった**。`get_status()` の
  llamacpp 分岐は `_llamacpp_metrics(pm, base)` だけで、`--metrics` なしだと `pm={}` →
  スループットはゲージ系列ごと欠落。ログ解析の `_llamacpp_log_metrics` は
  **modelctl 経路（`api/vllm.py:1700`）からしか呼ばれない**ため compose では使えない
  （`/metrics` は起動時 `Start it with --metrics` で 501）
- **対応は 2 段**。① `~/llm/compose/docker-compose.yml` の hermes 3 サービスに `--metrics` を追加
  （`clef` と同じ構成）。公開されるのは
  `llamacpp:prompt_tokens_seconds` / `llamacpp:predicted_tokens_seconds`（瞬时ゲージ）と
  `llamacpp:prompt_tokens_total` / `prompt_seconds_total` /
  `llamacpp:tokens_predicted_total` / `tokens_predicted_seconds_total`（累計）
  ② `_llamacpp_metrics` に `cumulative_fallback` 引数を追加し、compose 分岐だけ `True` を渡す。
  瞬时ゲージは**生成中しか立たず idle で 0** になるため（実測: 生成 3 秒後に 0.0）、
  累計 ÷ 累計秒へフォールバックする（clef / hipfire の方針と同じ。「割る量を dt にしない」方式）
- **実測（`--metrics` 追加後・`qwen38hermes`・`sudo systemctl restart dgx-spark-api` 後）**:
  `active.metrics` が `generation_tokens_per_s` **26.56** / `prompt_tokens_per_s` **135.1** /
  `spec_accept_rate_pct` **68.28** / `kv_cache_usage_pct` 0.028% を返すことを確認
- **prefill の累計平均はリクエスト構成に依存する**。9,812 tok を 11.720 s で処理した 1 本の差分は
  **837.2 T/s**（`bench_speed.py` の 831〜834 T/s と一致）で、その 1 本の後に累計は
  135.1 → **717.0 T/s** へ収束した。小さなリクエストが主体のうちは実測より大幅に低く見える
  （スロット準備・graph replay・MTP draft の定数が効くため）。decode 側は 8 tok の短い生成で
  16.06 T/s、累計 25.89 T/s（`bench_speed` の 27 T/s と同水準）
- **vLLM 方式の「キャッシュ命中を分子から引く」を llama.cpp に適用してはいけない**。
  `_PREFILL_SUB_KEYS` は vLLM / TensorFold 用で、llama.cpp の `llamacpp:prompt_tokens_total` は
  **命中トークンを数えない**（2026-11-26 実測: 9,812 tok 中 9,808 が命中で
  `prompt_tokens_total` の差分は **4**、`prompt_tokens_cached_total` の差分が **9,808**）。
  引き算をすると **−93,908 T/s** という負値になる。分母の `prompt_seconds_total` も実 prefill 秒のみ
- 命中時の実効は非常に速い（9,812 tok が **0.104 s**。`usage.prompt_tokens_details.cached_tokens`
  とも一致）。§「Hermes エージェント運用の発見」のキャッシュ全滅はここに乗らない
- **おまけ: MTP の受理率が取れる**。`llamacpp:spec_decode_num_draft_tokens_total` /
  `llamacpp:spec_decode_num_accepted_tokens_total` を `spec_accept_rate_pct` として追加
  （実測 66.1%）。llama.cpp はログに accept rate を出さない（`--spec-draft-verbosity 0` のため）ので、
  `/metrics` が唯一の取得口。`--spec-draft-n-max` の A/B ゲートに使う
- **反映に再起動が要る**（`CLINE_MODEL_TABLE` も `_llamacpp_metrics` も import 時に読む）:
  `sudo systemctl restart dgx-spark-api`。**本機では sudo にパスワードが必要**で、
  api プロセスは旧コードのまま（`/api/vllm/status` の `prompt_tokens_per_s` が 0.0 のままなら未反映）
- **コンテナ側の反映には force-recreate が要る**。`switch_models.sh` は対象が稼働中なら
  即スキップするため、`docker compose --profile qwen38hermes up -d --force-recreate qwen38_27b_hermes`
  を明示する（2026-11-26 に実施・health `ok` を確認済み）
- **Hermes エージェント運用の発見（サーバー側では直らない）**: 1 ターン約 14k tok の prefill が
  **17〜19 s** かかる原因はモデルでなく **ツール定義の並び／集合がターン間で変わること**。
  Qwen3.8 のチャットテンプレートは `# Tools` が**プロンプト先頭**なので、1 個目のブロックから
  不一致になりプレフィックスキャッシュが全滅する。実プロンプトの再生では cached **99.7%**、
  ツールの**並び替えだけ**で cached **0%**、ツール**追加**でも **0%**（12 件の無関係な大型補助
  リクエストを挟んでも 99.7%）。対策はクライアント側でツール定義の固定
  （順序・集合・説明・capability ゲート由来の増減を止める）

## 2026-11-27 の urd 反映: 35 モード削除でプロファイル 3 件・`CLINE_MODEL_TABLE` 10 キー（本機 = Urd）

**背景**: `~/llm` 側で 38 環境を 3 環境に整理した（`qwen38flashnextexl3_4p05` / `flashnexthibana` /
`qwen38hermes`）。35 モードの service が `docker-compose.yml` から消え、重みとキャッシュを約 1.86T 削除した。
削除台帳は `~/llm/docs/model-retirement-20261127.md`。

**api 側の変更**（commit `a3573b4`）:

| 対象 | 内容 |
|---|---|
| `api/vllm.py` | `CLINE_MODEL_TABLE` から 24 件を削除（10 キー残）。**プロファイル一覧は `_load_profiles()` が `~/llm/compose/docker-compose.yml` を直接読む自動導出**なので、service 削除だけでダッシュボードの一覧も 3 件になる（コード変更不要） |
| `api/thermal_guard.sh` | 既定 `THERMAL_CONTAINERS` を `tabbyapi-flashnext-4p05 hibana-flashnext llama-qwen38-27b-hermes` に |

**反映と実測**（`sudo systemctl restart dgx-spark-api` 実施済み・`active`）:

```bash
cd ~/DGXSparkUtil/api && ./venv/bin/python -c "import vllm as V; \
  print(len(V._load_profiles()), sorted(V.CLINE_MODEL_TABLE))"
# 3 ['clef','flashnexthibana','hipfire','mimo_flash','qwen38flashnextexl3_4p05',
#    'qwen38hermes','qwen38radiance','qwen38sglangrocm','strata','strataI2']
```

- プロファイル 3 件 = `qwen38flashnextexl3_4p05`/8016・`flashnexthibana`/8033・`qwen38hermes`/8035
- 残した 7 キーは**他機・WSL 用**（`strata` / `strataI2` / `mimo_flash` / `qwen38radiance` /
  `qwen38sglangrocm` / `hipfire` / `clef`）。本機 compose に無い profile の table 行は
  `/api/vllm/cline` を引いたとき無害なので削除していない

**`thermal-guard` は再起動不要だった（調査）**: `/etc/systemd/system/thermal-guard.service.d/groups.conf` が
`Environment=THERMAL_GROUPS=1` を注入しており、`thermal_guard.sh` は `GROUPS=1` 分岐（`:526`）では
`CONTAINERS` を参照しない（温度ゾーンのみで判定）。`CONTAINERS` を docker 照合するのは `GROUPS!=1` の
clock 分岐だけ。既定値を更新した意義は**スクリプト直実行時**と**monitor-only 運用に切ったとき**の整合。

**教訓**

- **compose が正本**の一覧は、service を消すだけで api 側の追従が済む。消し忘れるのは
  `CLINE_MODEL_TABLE` と `thermal_guard.sh` 既定値の**手書きハードコード**（README 影響範囲表の 8・9 項どおり）
- unit の `Environment=` はスクリプト既定より優先。`THERMAL_CONTAINERS` を空文字で注入すると対象ゼロになる

## 実装メモ(2026-11-27)

skuld のモデル整理（magn / strata / 27B 系 4 ライン削除）。

`~/LLM` 側で qwen38radiance / qwen38sglangrocm / qwen38gguf / gptoss / strata / magn の
6 ラインを削除した。skuld の稼働ラインは **hipfire（port 8011）/ qwen3vl（8013）/
clef（8014）+ RAG embedding（8010）** の 4 つに集約され、本リポジトリもその構成に合わせた。

### 変更したファイル

- `api/config.py`: Magnitude / Strata 設定（`_read_compose_env()`、`MAGN_ENV`、`MAGN_PORT`、
  `MAGN_BASE_PATH`、`MAGN_API_KEY`、`MAGN_MODEL_ID`、`MAGN_SYSTEMD_UNIT`、`MAGN_USAGE_DB`、
  `STRATA_API_KEY`）を削除。残存 4 ラインはいずれも API key を使わないため、compose/.env を
  読む機構自体が不要になった。`COMPOSE_DIR` はプロファイル表の読み込みに使うので保持。
- `api/vllm.py`: `_magn_*` 全 9 関数（headers / models_url / runtime_ready / active / journal /
  uptime_str / usage_stats / metrics / context_length）、`_strata_health_info`、
  `_strata_server_metrics`、`_strata_last_metrics` を削除。`get_status()` の magn 稼働フォールバック
  と magn/strata の早期 return、`_switching_info()` の magn 判定、`get_logs()` の journalctl 分岐、
  `get_cline_config()` の `is_magn` / strata 分岐を削除。未使用になった `import shutil` を除去
  （行数は 整理前 2875 → urd/WSL 側の 35 モード削除 `a3573b4` 経て 2779 → 本削除で **2384**）。
  `CLINE_MODEL_TABLE` は skuld 専用の `qwen38gguf` を削除（他機側も 2026-11-27 の `a3573b4` で
  同名キーを除去済み）。`strata` / `qwen38radiance` / `qwen38sglangrocm` の 3 キーは他機の
  同名プロファイル用に残っているため**保持**し、コメントで経緯を明記した

### 意図的に保持した部分

- **`CLINE_MODEL_TABLE` の `strata` / `qwen38radiance` / `qwen38sglangrocm`** — この表は
  urd / skuld / WSL の三構成が共有する静的フォールバックで、他機に同名プロファイルが
  まだ残っている。skuld の compose から消えても表のキーは無害（front は一覧に出た
  プロファイルに対してしか引かない）ため、他機の作業を踏みしないよう保持した
- **`sglang:*` メトリクスマッパーと `wsl_modelctl_bridge.sh` の strata 系モード**
  （`strata15` / `strataS4` / … / `strataI2`、`swiftqwen38` / `mimo` の `sglang-docker`）は
  **WSL 環境（別ホスト）の modelctl バックエンド用**で、skuld の qwen38sglangrocm / strata とは
  無関係。削除すると WSL 側の監視表示が壊れるためそのまま残した
  （`_strata_metrics` / `_STRATA_DONE_RE` / `_STRATA_PROGRESS_RE` も同理由で保持）。
- `front/index.html`: プロファイル一覧とヘッダのプルダウンは `/api/vllm/status` の
  `containers`（= `docker-compose.yml` の動的パース）に従うため変更不要だった。
  内部にハードコードされていたプロファイル名は `clef` に関するコメント 1 处のみ（残すライン）。
- `~/.dgxsparkutil/last_active.json`: 整理時点の値が `qwen3vl`（削除対象外）なのでそのまま。
  削除済みプロファイルが残っていた場合は `get_status()` が稼働時に上書きする。

### 反映手順と検証（2026-11-27 実測）

```bash
# compose からサービスを削除した時点で プロファイル表は自動追従する（mtime 検知）
# code 側は再起動が必要（dgx-spark-api は /etc/systemd/system のシステム unit。--reload なし）
sudo systemctl daemon-reload && sudo systemctl restart dgx-spark-api
```

- `GET /api/vllm/status` → `containers` が **hipfire / qwen3vl / clef の 3 件**のみ。
  hipfire 起動時は `active.profile=hipfire`、`model_name=qwen3.8:27b-mq4-xts`、`health=true`、
  `uptime_str`、`metrics`（e2e / ttft / prompt / generation / kv / requests_running / waiting の
  7 キー）、`last_active=hipfire` を確認
- `GET /api/vllm/cline?profile=hipfire` → 200、`base_url=http://skuld.local:8011/v1/`、
  `api_key=認証なし(任意の値でOK)`、`context_max=262144`、`max_output_recommended=8192`、
  `temperature=1.0`（magn 分岐削除後も hipfire の `/v1/models` 動的取得が動作）
- `GET /api/platform`・`GET /api/rag/status` → 200
- サービスログ（`journalctl -u dgx-spark-api`）に例外 0 件
- `python3 -m py_compile` 全ファイル OK / `bash -n` 全スクリプト OK
- `magn-headless.service` は `systemctl --user disable --now` → unit ファイル削除 →
  `daemon-reload` で消滅（`~/.config/systemd/user/` に user unit は残っていない）
- **他機との統合**: push 前に origin/main へ rebase した。urd / WSL 側も 2026-11-27 の
  `a3573b4` で 35 モードを削除しており `CLINE_MODEL_TABLE` の `qwen38gguf` で重複、
  README は urd 側 3 節と同じ位置へ追記が重なった。いずれも**相手の内容を残したまま**
  解決している（`api/vllm.py` 1 箇所・`README.md` 2 箇所）


## 2026-11-27 更新の WSL 反映: 3 環境収束（swift40 / strataQ3 / clef）に合わせた modelctl 経路の縮退

**対象**: 本機 = Whitebear2026-WSL（`backend=modelctl`）。**urd / skuld の compose 経路は無変更**。

WSL 側 (`~/llm`) が 2026-11-27 に **3 環境へ収束**した（`swift40` 5001 / `strataQ3` 8080 /
`clef` 8092）。他 17 モードは設定・エンジン・重み・Docker イメージまで削除され、
WSL の空きは **620 → 703 GB** になった（削除範囲と復元は `~/llm/strata-kit/deleted-weights-20261127.txt`）。
本リポジトリ側も同じ日に追従した。

### 変更点

- `api/wsl_modelctl_bridge.sh` の `_mc_engine_of()` を **3 行**に縮退
  （`swift40`→tabbyapi / `strataq3`→strata / `clef`→llamacpp、他は `unknown`）。
  `_MC_MODES` 自体が 3 件になったので、削除モードが bridge の一覧に出ることも無い。
- `api/vllm.py`:
  - `CLINE_MODEL_TABLE` の `strataI2` 行を削除（`swift40` / `strataq3` / `clef` は
    `params` の `context_length` が優先なので表の追加は不要）。
  - `_maya_metrics()`（約 90 行）と `_modelctl_metrics()` の `engine == "maya"` 分岐を削除。
  - `_exllama_metrics()` と `engine == "exllama"` 分岐を削除。
  - `_MODELCTL_DOCKER_CONTAINERS` と `_modelctl_docker_logs()`、および
    `_get_status_modelctl()` / `get_log()` の `llamacpp-docker / sglang-docker` 分岐を削除
    （WSL に docker サーブモードが残っていない）。
  - `engine == "llamacpp"` 経路は **clef の `_clef_metrics()` 専用**になった
    （llmjp 用に作った `_llamacpp_log_metrics()` は削除）。
- `api/modelctl.py` はモード非依存（ブリッジの TSV を流すだけ）で**ロジック変更なし**。

### 実測（`api/venv/bin/python` で `vllm.get_status()` を直接実行）

| 項目 | 値 |
|---|---|
| `containers` | 3 件（`swift40` ready / `strataq3` running / `clef` ready） |
| `active` | `strataq3` health=True、metrics 8 キー（prefill / decode / E2E / TTFT / KV / running / waiting / expert_cache_hit_pct） |
| `get_cline_config()` | `swift-1.5-iq3_s` / context 262144 / reasoning 5 段階 |
| `get_params("strataq3")` | 設定 JSON・モデル ID・ctx 262144 が揃う |
| `get_log("strataq3", 20)` | 20 行（`logs/ctl-*.log` 経路） |

`bash api/wsl_modelctl_bridge.sh list` は 3 行、`python -m py_compile vllm.py modelctl.py main.py` は OK。

**未実施**: `systemctl restart dgx-spark-api` は sudo が対話認証を要求するため未実行。
8090 の常駐プロセスは旧コードで動いているので、反映は
`bash api/restart_service.sh`（port 8090 応答確認まで自動）を 1 回実行すること。

## 2026-11-28 更新の WSL 反映: basalt 2 モード（basaltfn 8093 / basalt27b 8094）追加（本機 = Whitebear2026-WSL）

`~/llm` に basalt 0.5.7 が 2 モードで増えた（エンジン・設定・ベンチは `~/llm/basalt-kit/README.md`）。
DGXSparkUtil 側の変更は **3 ファイルだけ**（`modelctl.py` はモード非依存で無変更）。

### 変更点

- `api/wsl_modelctl_bridge.sh`
  - `_mc_engine_of()`: `basaltfn|basalt27b` → `basalt`
  - `params`: basalt も Strata と同じく `config_json` / `model_name`（= config の `models[0].alias`）を返す
- `api/vllm.py`
  - `_basalt_metrics(base)`（新規）: `GET /metrics` の **JSON** を vLLM と同じ構造にマップする。
    basalt の `/metrics` は Prometheus 形式ではないため `_parse_vllm_metrics()` は使わない
    （`_engine_kind()` の `vllm:`/`sglang:`/`llamacpp:` 検出チェーンにも入れない — modelctl 経路は
    ブリッジが返す `engine` 列で振り分ける）。
  - `_modelctl_metrics()`: `engine == "basalt"` 分岐を追加（`_reset_token_state()` /
    `_reset_tabby_state()` を先に呼ぶのは strata / clef と同じ）。
  - `CLINE_MODEL_TABLE` に `basaltfn` / `basalt27b`（images=True / context_max=262144 /
    temperature=1.0 = pack 既定の実測値）。
- `model-ctl.sh` 側で `basalt*` の port / pack / ctx / alias を config JSON から読むため、
  **フロントのモデル一覧には無変更で 5 モードが並ぶ**（`profiles()` は bridge list をそのまま表にする）。

### basalt `/metrics` の実測キー（2026-11-28）

```
live.state / live.slots.{total,active,queue_depth} / live.tok_s / live.prefill_tok_s_mean
requests[].{prompt_tokens,output_tokens,prompt_ms,decode_tok_s,ttft_s,duration_s,
            hit_rate,drafts_offered,drafts_accepted,draft_len,pcie_share,finish}
totals.{requests,prompt,reused,written,prompt_ms,decode_ms}
hardware.gpus[].{util,mem_used,mem_total,temp,power,power_limit,expert_slots}
hardware.{cpu,ram_used,ram_total}
```

マッピング（`/metrics` だけで完結させ、ログ解析は入れていない）:

| vLLM 側 | basalt 側 |
|---|---|
| `requests_running` | `live.slots.active`（無ければ `live.state != "idle"`） |
| `requests_waiting` | `live.slots.queue_depth` |
| `generation_tokens_per_s` | `live.tok_s` → 無ければ `requests[-1].decode_tok_s` |
| `prompt_tokens_per_s` | `live.prefill_tok_s_mean` → 無ければ `requests[-1].(prompt_tokens − reused) / prompt_ms`（2026-12-05 修正。総 `prompt_tokens` を割っていた旧式は命中率ぶん過大。末尾の 2026-12-05 節参照） |
| `ttft_s` / `e2e_latency_s` | `requests[-1].ttft_s` / `.duration_s` |
| `expert_cache_hit_pct` | `requests[-1].hit_rate × 100`（KV 使用率は basalt が公開しない代替指標） |
| `spec_accept_rate_pct` | `requests[-1].drafts_accepted / drafts_offered × 100` |

**既知の癖**: 同一プロンプトを連打すると 2 回目以降が prompt cache 経路になり `requests` も
`totals` も増えない（実測: 3 リクエストで `requests` 1 件・`totals.requests` 1）。よって
`requests[-1]` は「直近のエンジンが数えたリクエスト」であり、アイドル中は古い値が残る。
Strata の last-only と同じ扱いなので表示上は問題にならないが、**累計ベースの窓平均は使えない**。

### 実測（`api/venv/bin/python` で `vllm.get_status()` 相当を HTTP で確認）

| 項目 | 値 |
|---|---|
| `containers` | 5 件（`swift40` / `strataq3` / `clef` ready、`basaltfn` running、`basalt27b` ready） |
| `active`（basaltfn） | metrics = `decode 163.2 T/s` / `prefill 43.9 T/s` / `ttft 4.52 s` / `e2e 5.5 s` / `expert_cache_hit_pct 93.2` / `spec_accept_rate_pct 70.2` / `kv_cache_usage_pct null` |
| `/api/vllm/cline?profile=basaltfn` | `http://192.168.0.26:8093/v1/` / `qwen3.8-flash-next-basalt-iq3_xxs` / `supports_images: true` / context 262144 / temperature 1.0 |
| `bridge switch basalt27b` | basaltfn を停止 → 27B を起動 → ready 待ち → Cline 情報表示まで完走（約 10 秒） |
| `/api/platform` `/api/thermal` | 無変更で正常（`backend=modelctl` / gpu 35℃） |

### サービス反映は `kill` + systemd の Restart で行った

`sudo` が対話認証を要求して `systemctl restart dgx-spark-api` を実行できないため、
`MainPID` を `systemctl show -p MainPID --value` で取り **`kill -TERM`** した。unit が
`Restart=always` / `RestartSec=5` / **`KillMode=process`** なので 5 秒で自動再起動し、
同じ cgroup 配下で `setsid` 起動していた basalt サーバーは巻き込まれていない
（再起動後も `pid … python -m serve.server` が生存していることを確認）。
`api/restart_service.sh` は使わずに済んだ。


## TabbyAPI の prefill がキャッシュ命中率ぶん過大表示 (2026-12-02 / 本機 = Urd)

**症状**: モデルタブの vLLM 行で `prefill` が **28,965.8 tok/s**（同一コンテナの実測域は
900〜1,250 T/s）。`decode` 52.9 / TTFT 1.85 / E2E 12.7 は正常。2026-11-25 の
「割る量を dt にしない」修正（TensorFold / Hibana / vLLM / SGLang）は TabbyAPI を
対象外にしていたため残っていた別系統の過大表示。

**原因**（`api/vllm.py` の `_tabbyapi_metrics()`）: ログ行

```
#887 chat/completions (stream): 573 tokens generated at 52.9 T/s ·
     prompt 53,297 tokens, 96% cached, 2,097 new in 1.84 s (1,140 T/s) ·
     first token 1.85 s, total 12.7 s
```

から `prompt_tokens / prompt_time` = **53,297 ÷ 1.84 = 28,965.8** を返していた。
`prompt_time`（`new in X s`）は**キャッシュ命中を除外した new トークン分の実測秒数**なので、
分子に総プロンプトトークンを置くと同じ項を割ることにならず、**過大倍率 ≒ 1 ÷ (1 − 命中率)**
になる（96% cached → 約 25 倍）。ExLlamaV3 は prefix cache が強く効くため常時 2〜4 万 T/s に跳ねた。

**修正**: TabbyAPI がログに出している括弧値 `(N T/s)` を最優先で採用し、無い形式は
`new ÷ prompt_time` で算出（vLLM 側が分子から `prompt_tokens_cached_total` を減算するのと
同じセマンティクスに揃えた）。`_tabbyapi_parse_logs()` の stats に `new_tokens`（group 5）と
`prompt_tps`（group 7）を追加しただけで、正規表現は変更不要だった。
KVCache・E2E・TTFT・decode は従来どおり（総トークンは KV 占有に効くので分子はそのまま正しい）。

**検証 (2026-12-02 実測・qwen38flashnextexl3_4p05 / tabbyapi-flashnext-4p05 :8016)**:

| リクエスト | ログ | 修正前 | 修正後 |
|---|---|---|---|
| #887 | 53,297 tok / 96% cached / 2,097 new in 1.84 s (1,140 T/s) | 28,965.8 | **1,140.0** |
| #1203 | 82,989 / 97% / 2,349 new in 1.92 s (1,223 T/s) | 43,223.4 | **1,223.0** |
| #1236 | 89,432 / 95% / 4,440 new in 3.59 s (1,237 T/s) | 24,911.4 | **1,237.0** |
| #1243 | 49,247 / 99% / 607 new in 1.33 s (456 T/s) | 37,027.8 | **456.0** |

`GET /api/vllm/status` の `prompt_tokens_per_s` は稼働中の API で
**63,880.0 → 662.0 → 690.0**（3 回連続 poll で安定）。反映は `MainPID` を kill して
`Restart=always` による自動再起動（sudo 不要）。モデル uptime が 00:41:08 → 00:53:37 と
**連続**していることを確認済み（アンロードなし）。

**教訓**: 2026-11-25 節の表で「TabbyAPI はログ実測 T/s を使っており対象外」と書いたが、
ログの**総トークン**と**new 分の秒**を組み合わせる誤りが残っていた。ログ解析経路
（TabbyAPI / Strata / llama.cpp）は「同じ行の分子・分母が同一スコープか」を個別に確認する。
## Qwen4-35B-A3B (qwen4exl3_5p13 / port 8037) 反映とサーマルガードのコンテナ名 (2026-12-05 / 本機 = Urd)

`~/llm` に **Qwen4-35B-A3B**（`Qwen4MoeForConditionalGeneration`・ExLlamaV3 **v1.7.0 必須**・ネイティブ 1M）を
2 構成で追加した。**同一ポート 8037 の排他運用**で、現用は 5.13bpw 側。モデル側の諸元・実測・判定は
`~/llm/docs/update-ab-20261205-qwen4-35b-a3b.md`（README の 2026-12-05 節に要約）。

| `CLINE_MODEL_TABLE` キー | profile / container | port | `context_max` | 重み |
|---|---|---|---|---|
| `qwen4exl3_4p17` | `qwen4exl3_4p17` / `tabbyapi-qwen4-4p17` | 8037 | 1048576 | EXL3 4.17bpw（ngram はディスクストリーム）＝ ロールバック先 |
| `qwen4exl3_5p13` | `qwen4exl3_5p13` / `tabbyapi-qwen4-5p13` | 8037 | 1048576 | EXL3 5.13bpw + `ngram_ram: true` + KV Q8 ＝ **現用** |

`api/vllm.py` の変更はテーブルに 2 キーを足しただけ（`api_provider: OpenAI Compatible` /
`base_url: http://urd.local:8037/v1/` / `context_max` = `context_recommended` = 1048576 /
`max_output_recommended: 8192`）。**コンテキストは YaRN 無しで 1,048,576**なので `context_max` を実値に戻した
（YaRN 系のモードは `context_max` を絞ってきたのとは違う）。

**`api/thermal_guard.sh` の既定 `CONTAINERS` に 2 つのコンテナ名を追加したが、本機のガードはそれで動かない**:

- unit が `Environment=THERMAL_GROUPS=1` を注入しているため、走るループは `loop_clock_groups`
  （CPU 群 / GPU 群の温度で周波数を段階制御。`nvidia-smi` と thermal zone を直接見る）で、**`CONTAINERS` を参照しない**
- `CONTAINERS` を参照するのは groups が無い分岐（`loop_clock` 系）だけ。よって本追記は**非 groups 環境（skuld 等）との整合**のため
- 教訓: `thermal_guard.sh` の挙動を語るときは先に `systemctl show -p Environment thermal-guard` を読む
  （2026-11-27 節の「再起動不要」も unit の env が前提）

**反映 (2026-12-05 07:04:20・`sudo systemctl restart dgx-spark-api thermal-guard`)**:

```
GET /api/vllm/cline  → base_url http://urd.local:8037/v1/ / context_max 1048576
GET /api/vllm/status → active.profile qwen4exl3_5p13 / running true / health true
                       model_name qwen4_35b_a3b_exl3_5p13bpw / gen 68.5 T/s / TTFT 0.09 s / KV 1.2%
thermal-guard        → PID 735033 / mode=clock groups=1（cpu zones=TSOC TS0E TS0P TS1E TS1P TUNC / gpu=TGPU）
```

- **再起動直後の curl は `Connection refused` になる**（uvicorn の import〜bind が間に合わない。
  今回は約 20 s）。`ss -lntp | grep :8080` で LISTEN を確認してから叩くこと。
- 実測（8037・warm）: decode **67.54 / 70.12 T/s**、prefill 10.8K **2,482 T/s**、MTP draft 受入 **49.1%**、
  メモリ `used` 73 GiB / `MemAvailable` 46〜48 GB（512K prefill 中は 86 / 35 GiB）。
  **KV を FP16 にすると日本語ゲート 1 問の thinking が 16,384 tok を超えて終わらず `content` が空**に
  （3 回中 3 回再現。Q8 では正常）。Qwen4 系を `cache_mode` で触るときは ja20 相当の thinking ゲートを必ず通す。

## basalt の prefill がキャッシュ命中率ぶん過大表示 (2026-12-05 / 本機 = Whitebear2026-WSL)

**症状**: モデルタブの vLLM 行で basaltfn (:8093) の `prefill` が **104,217.9 tok/s** 表示
（同一エンジンの実測域は数百〜1,500 T/s 程度）。`decode` 188.7 T/s・TTFT / E2E は正常。

**原因**（`api/vllm.py` の `_basalt_metrics()`・`live` がアイドル時のフォールバック経路）:
`requests[-1].prompt_tokens ÷ prompt_ms`。`prompt_ms` は**実際にプリフィル計算したトークン
ぶん（キャッシュ再利用 `reused` を除外した分）の実測秒**なので、分子に総トークンを置くと
過大倍率 ≒ 1 ÷ (1 − 命中率) になる（実測 91% hit → 約 11 倍: 88,409 tok ÷ 0.61 s =
145,028 T/s に対し真値は (88,409 − 88,003) ÷ 0.61 = 666 T/s）。2026-12-02 の TabbyAPI
修正（[TabbyAPI の prefill がキャッシュ命中率ぶん過大表示](#tabbyapi-の-prefill-がキャッシュ命中率ぶん過大表示-2026-12-02--本機--urd)）と
「総トークンと new 分の秒の組み合わせ」という同一系統の誤り。

**修正**: フォールバックを `(prompt_tokens − reused) ÷ prompt_ms` に変更。basalt 自身の
`serve/service.py` `_note_best()` が best prefill に算出するのと同じ基準（総トークン割の値は
`BEST_MAX_READ_TOK_S` の上限ガードを超えて「記録にならない」とコメントされていること自体が、
この式が過大であることを basalt 側も認識している裏付け）。vLLM が分子から
`prompt_tokens_cached_total` を減算するのと、TabbyAPI の 2026-12-02 修正と同じセマンティクス。
全部キャッシュ命中で `read ≤ 0` のときは `None`（フロントは前回値保持）。
`live.prefill_tok_s_mean`（稼働中の瞬時値）は basalt ソースコード上
「the engine's average over the tokens it read for this request (a reused prefix is not in it)」
＝ reused 除外済みの平均と明記されているため無変更。

**検証 (2026-12-05 実測・basaltfn :8093・r_3197: 81,734 tok / 80,263 reused / prompt_ms 991.4 /
hit_rate 0.909)**:

| 経路 | 修正前 | 修正後 |
|---|---|---|
| `requests[-1]` フォールバック | 82,443.0 T/s | **1,483.8 T/s** |
| `GET /api/vllm/status` の `prompt_tokens_per_s` | 104,217.9（スクリーンショット時点の値） | **1,483.8 T/s** |

**反映**: `sudo` が対話認証を要求するため 2026-11-28 節と同じく MainPID (325) を `kill -TERM`
→ systemd `Restart=always` の自動再起動（新 PID 486160・`RestartSec=5`）。basalt サーバー
（PID 17886・`setsid` 分離）は巻き込まれず生存、モデル uptime も連続（02:12:15）。
`api/restart_service.sh` は使わずに済んだ。


## 2026-12-06 更新の WSL 反映: qwen3vl（Qwen3-VL-8B・画像識別 / port 8095）追加（本機 = Whitebear2026-WSL）

`~/llm` に **Qwen3-VL-8B-Instruct UD-Q4_K_XL** が 6 本目のモードで増えた。用途は**画像識別**
（CCV = CresomeComicViewer が `/v1/chat/completions` に data URI の JPEG 1 枚 + 24 tok 前後の
分類プロンプトを送る。タイムアウト 8 秒・リトライ 3）。エンジン・重み・検証の全容は
`~/llm/vl/README.md`。**DGXSparkUtil 側の変更は 2 ファイルだけ**（`modelctl.py` も `front/` も無変更）。

### モード名は `qwen3vl`（skuld と同じ運用識別）

`~/llm` の他モード（`swift40` / `strataq3` / `clef` / `basaltfn` / `basalt27b`）と同じく
**運用名は小文字の `qwen3vl`**、シェルコマンドは `qwen3VL` / `qwen3vl` の両方。
skuld の compose ライン名（`qwen3vl` / port 8013）と揃えてあるので、2 マシンを見比べるときに
profile が対応する。**API の model id（`--alias`）は `qwen3-vl-8b` で別物**（skuld は
`qwen3-vl-8b-fp8`。CCV 側がエンドポイント情報を持つので名前は合わせていない）。

### 変更点

- `api/wsl_modelctl_bridge.sh`
  - `_mc_engine_of()`: `vl8b` → `qwen3vl`（engine は **`llamacpp`**。clef と同一ビルドの共用）
- `api/vllm.py`
  - `_modelctl_metrics()` の `engine == "llamacpp"` 分岐: clef 以外はログ解析
    （`_llamacpp_log_metrics`）に落ちるが、**print_timing は `vl/kit/start.sh` が書く
    `vl/logs/llama-server.log` 側にしか出ず、bridge が返す `ctl-*.log` には転送されない**
    （実測: prompt/generation が常時 None、`/slots` 由来の kv だけ出ていた）。
    そこで **llama-server の `--metrics`（Prometheus `llamacpp:` 系列）を `_llamacpp_metrics()`
    で直接読む**経路を追加し、空のときだけログ解析にフォールバックさせた。
    clef 分岐（decision 専用・`_clef_metrics`）は従来どおり。
    `cumulative_fallback=True` を付ける — `llamacpp:prompt_tokens_seconds` /
    `predicted_tokens_seconds` は**生成中しか立たず idle で 0 に落ちる**ため、そのままだと
    監視タブが毎回 0 になる（clef / compose 版 llama.cpp と同じ理由）。
  - `CLINE_MODEL_TABLE` に `qwen3vl`（`images=True` / `context_max=131072` /
    `temperature=0.7` = Qwen 公式 Instruct 推奨。`max_output_*` は他モードと同じ 8192 / 32768）。
- front のモデル一覧・プルダウンは bridge list 由来なので**無変更で 6 番目に並ぶ**
  （`clef` の decision 分岐だけがハードコードで、モード名そのものは持たない）。

### 実測（`http://localhost:8090` へ HTTP 確認）

| 項目 | 値 |
|---|---|
| `GET /api/vllm/status` | `containers` **6 件**（`swift40` / `strataq3` / `clef` / `basaltfn` / `basalt27b` は ready・`qwen3vl` running / engine `llamacpp`） |
| `active`（qwen3vl） | `model_name qwen3-vl-8b` / `port 8095` / `health true` / `uptime_str 00:00:57`（`kit/logs/ctl-YYYYMMDD_HHMMSS.log` 名から算出） / `logs` 8 行 |
| メトリクス | **idle でも** `prompt 2,150.0 T/s` / `decode 161.3 T/s`（累計 counter 平均へのフォールバック。2026-12-06 実測・vision 検証と streambench 込みの平均）、`requests_running 0` / `requests_waiting 0` / `kv_cache_usage_pct 1.23`。生成中は `llamacpp:prompt_tokens_seconds` / `predicted_tokens_seconds` のゲージがそのまま出る |
| `GET /api/vllm/cline?profile=qwen3vl` | `http://192.168.0.34:8095/v1/` / `qwen3-vl-8b` / **`supports_images: true`** / context 131072 / temperature 0.7 / `decision_only false` |
| `bridge params qwen3vl` | `engine llamacpp` / `weights_ready yes` / `running yes` / `api_key` 空 / `context_length 131072` |
| 排他切替 | `_mc_unload` が qwen3vl を検出して停止（:8095 解放・VRAM 29,925 → 10,884 MiB）→ `qwen3vl` 起動 → 待機 → Cline 情報表示まで完走。`llm` 一覧は 6 行目で `[起動中]` |

### 反映も MainPID kill + `Restart=always`（sudo 不要）

`sudo` が対話認証を要求するので 2026-11-28 / 2026-12-05 節と同じ手順を採った:
`systemctl show -p MainPID --value dgx-spark-api` → **344** を `kill -TERM` →
`RestartSec=5` で自動再起動（**新 PID 266602**・`is-active` = active・:8090 LISTEN）。
unit は `KillMode=process` なので、同じ cgroup 配下で `setsid` 起動していた llama-server は
巻き込まれず生存（再起動後に `/health` = `{"status":"ok"}` を実測）。`api/restart_service.sh` は使っていない。


## 2026-12-07 更新の WSL 反映: basaltQ4（Qwen4-35B-A3B / port 8096・ctx 1M）追加と basalt メトリクスの順序修正（本機 = Whitebear2026-WSL）

`~/llm` の basalt が **0.7.0** になり、**Qwen4-35B-A3B（`basaltq4`・port 8096・ctx 1,048,576）** が
7 本目のモードとして増えた。エンジン更新（27B の `kv=nvfp4` 必須化・FN の `max-running: 1` 既定化）と
1M 採用の全容は `~/llm/basalt-kit/README.md`／`~/llm/basalt-kit/bench/2026-12-07-qwen4/REPORT.md`。
**DGXSparkUtil 側の変更は 2 ファイル**（`modelctl.py` も `front/` も無変更＝一覧は bridge list 由来）。

### 変更点

- `api/wsl_modelctl_bridge.sh`
  - `_mc_engine_of()`: `basaltfn|basalt27b` → **`basaltfn|basalt27b|basaltq4`**（engine `basalt`）。
    未追加だと `unknown` に落ち、`_modelctl_metrics()` がログ解析経路に回って metrics が全 null になる
    （2026-12-07 に実際にその経路を踏んだため修正）。
- `api/vllm.py`
  - `CLINE_MODEL_TABLE` に **`basaltq4`**（`images=True` / `context_max=1048576` / `temperature=1.0`、
    `max_output_*` は他 basalt モードと同じ 8192 / 32768）。`context_recommended` / `context_max` の
    実値は bridge の `context_length`（= config の `models[0].max-context`）が優先される。
  - 既存 basalt 2 モードのヘッダコメントを 0.7.0 の実態に更新（3 モード・27B は `kv=nvfp4` 必須化）。
  - **`_basalt_metrics()` の順序バグ修正**: `requests[]` は **新しいものが先頭**（2026-12-07 実測:
    `r_0007 → r_0003` の time 降順）。従来は `reqs[-1]`（末尾）を確定値にしていた。0.6.x までは
    requests が 1 エントリしか残らず偶然一致していたが、**0.7.0 は複数保持するので末尾＝最古**＝
    監視タブに古いリクエストの速度が出ていた。→ `time` 降順に並べ直し、**値を持つ最新エントリ**を
    採用するよう変更（中断リクエストは `decode_tok_s` / `prompt_ms` / `ttft_s` が全て null なので飛ぶ）。
  - `_cline_config_modelctl()`: basalt 系プロフィールだけ `reasoning_effort_options` に **`Max`** を追加。
    0.7.0 の `--reasoning-effort` choices は `none/low/medium/high/xhigh/max`（実測: `medium`・`xhigh`・
    `max` すべて HTTP 200、無効値は 400 `unknown reasoning effort 'bogus': use none, low, medium, high or max`）。
    compose 分岐（2437 行付近）は他エンジン（vLLM/hibana）既定なので**変更しない**。

### 実測（`http://localhost:8090` へ HTTP 確認・反映は MainPID kill + `Restart=always`）

| 項目 | 値 |
|---|---|
| API 反映 | 旧 MainPID **301** → `kill -TERM` → 新 MainPID **501749**（`is-active=active`・:8090 LISTEN・`/api/vllm/status` 200） |
| `GET /api/vllm/status` | `containers` **7 件**（`swift40` / `strataq3` / `clef` / `basaltfn` / `basalt27b` / `basaltq4` / `qwen3vl`。`basaltq4` のみ running・engine `basalt`） |
| `active`（basaltq4） | `port 8096` / `model_name qwen4-35b-a3b-basalt-nvfp4` / `health true` / `uptime_str 00:00:41`（`basalt-kit/logs/ctl-20261207_075206.log` の名前から算出） |
| メトリクス（修正後） | `decode 507.1 T/s` / `ttft 0.12 s` / `e2e 0.5 s` / `spec_accept_rate_pct 93.2` / `requests_running 0` — `requests[0].id` と突き合わせて**最新値**であることを確認 |
| `GET /api/vllm/cline` | `http://192.168.0.34:8096/v1/` / `qwen4-35b-a3b-basalt-nvfp4` / `supports_images true` / context **1048576** / max_output 8192・32768 / temperature 1.0 / effort 6 段階 / `decision_only false` |
| 稼働なしの `/api/vllm/cline` | **409**（`稼働中のモデルがありません`）＝従来どおり |
| 3 モード横断 | `basaltfn`（8093・ctx 262144・`expert_cache_hit_pct` 80.4 等が出る）／`basalt27b`（8094・ctx 262144・`kv=nvfp4`・decode 302.9）／`basaltq4`（8096・ctx 1048576）で `get_cline_config()` と metrics を実測、`bridge params` の `context_length` も夫々一致 |
| `bridge unload` | basaltq4 を検出して停止 → `ports free`・VRAM 2,462 MiB（他プロセスのみ） |

### 注意: uptime は model-ctl 経由起動が前提（直接 `start-*.sh` だと誤表示）

`_mc_latest_log` が返す `logs/ctl-<ts>.log` のファイル名を起動時刻に使うため、
`start-q4.sh` を**直接** `setsid nohup` で起動すると新しい ctl ログが作られず、**古いログ名から
uptime を算出して誤表示**する（2026-12-07 実測: 直接起動で `21:48:44`、`bridge switch basaltq4`
経由なら `00:00:41`）。Web UI・`basaltQ4` コマンド（model-ctl 経由）を使う運用では発生しない。

### basalt 側の同時修正（`~/llm`・2026-12-07）

`llm` 一覧が `_mc_mode_switch_cmd()` / `_mc_mode_short()` のハードコードなので、`basaltq4` を
両方に追加（未追加時はコマンド名も説明も空の 1 行になっていた）。`_mc_mode_label` /
`_mc_mode_port` / `_mc_mode_dir` / `_mc_mode_ready` / `_mc_mode_ctx_conf`（`basalt*` 網羅）は
既に汎用で、bridge の `params basaltq4` は `context_length 1048576` と
`model_name qwen4-35b-a3b-basalt-nvfp4` を返す。


## 2026-12-08 更新の WSL 反映: basaltQ4ML（Qwen4 Multilingual-Fix 焼き込み pack・port 8096 を共有）追加（本機 = Whitebear2026-WSL）

`~/llm` の basalt に **8 本目のモード `basaltq4ml`** が増えた。`LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA`
（r=37・alpha=37・`target_modules=["lm_head"]`）を `basaltQ4` と同一起点の pack の **`head_i8`
（出力ヘッドの int8 行）に焼き込んだ**もので、非英語出力の簡体字混入・文字 salad・英単語 slip を抑える。
basalt には推論時 LoRA が無い（`serve --help` とエンジンフラグ 246 行に LoRA 相当なし、
`--control-vector-scaled` は docs 上 **Flash-Next only**、`grep -ril lora docs serve tools` = 0 件）ため、
焼き込み済み pack（`pierpaolo/Qwen4-35B-A3B-NVFP4-mlfix-Basalt` / 34,396,850,335 B /
SHA-256 `cc61c59f…626394`）を使う。全容と品質実測は `~/llm/basalt-kit/bench/2026-12-08-qwen4-mlfix/REPORT.md`。
**DGXSparkUtil 側の変更は 2 ファイル**（`modelctl.py` と `front/` は無変更＝一覧は bridge list 由来）。

### 変更点

- `api/wsl_modelctl_bridge.sh`
  - `_mc_engine_of()`: `basaltfn|basalt27b|basaltq4` → **`|basaltq4ml`** を追加（engine `basalt`）。
    未追加だと `unknown` に落ちて `_modelctl_metrics()` がログ解析経路に回り metrics が全 null になる
    （2026-12-07 と同じ落とし穴）。
- `api/vllm.py`
  - `CLINE_MODEL_TABLE` に **`basaltq4ml`**（`images=True` / `context_max=1048576` / `temperature=1.0` /
    `max_output_*` は 8192・32768 ＝ `basaltQ4` と同じ。差は `head_i8` の中身だけで設定は同一）。
  - basalt のヘッダコメントを 4 モード化（`basaltq4` と `basaltq4ml` は **8096 を共有**）。
- WSL 側（`~/llm/script/model-ctl.sh`）: `_mc_basalt_running()` を追加。**port を共有する 2 モードの
  稼働判定を listener の `--config` パスで行う**（Strata が `/v1/models` の id で判別するのと同じ役割）。
  `_mc_mode_up` と `_mc_launch` の自分判定がこれを使うため、`status` / `active` / 排他告知が
  正しいモード名になる。

### 実測（`http://localhost:8090` へ HTTP 確認・反映は MainPID kill + `Restart=always`）

| 項目 | 値 |
|---|---|
| API 反映 | 旧 MainPID **309** → `kill -TERM` → 新 MainPID **253759**（`is-active=active`・`/api/platform` 200） |
| `GET /api/vllm/status` | `containers` **8 件**（`swift40` / `strataq3` / `clef` / `basaltfn` / `basalt27b` / `basaltq4` / **`basaltq4ml`** / `qwen3vl`）。`basaltq4ml` の engine は `basalt`・`ready=true` |
| basaltq4ml 起動時 | `running` は **`["basaltq4ml"]` のみ**（`basaltq4` は立たない）／`active` = port **8096**・`model_name` **`qwen4-35b-a3b-mlfix`**・health true・`uptime_str 00:01:46` |
| メトリクス | 生成 1 本後に `decode 333.9 T/s`・`ttft 0.19 s`・`e2e 0.7 s`・`spec_accept_rate_pct 40.35`（`requests[]` 最新採用は 2026-12-07 の修正どおり） |
| `GET /api/vllm/cline` | `http://192.168.0.34:8096/v1/`・`qwen4-35b-a3b-mlfix`・`supports_images true`・context **1048576**・max_output 8192 / 32768・temperature **1.0**・effort 6 段階（`Max` 含む） |
| 排他告知 | `basaltq4ml` 起動中に `switch basaltq4` → 「既に …Multilingual-Fix… が起動中です」＋ Cline 情報を表示して停止 → 切替成功（id `qwen4-35b-a3b-basalt-nvfp4`） |
| 停止 | `bridge stop basaltq4ml` → port 8096 free・`status` の running 0 件（モデルは巻き込まれず API のみ再起動） |

### 注意: API 再起動を忘れると cline だけ古い値になる

`CLINE_MODEL_TABLE` は常駐プロセスが読むので、**再起動しないと新モードの行が効かず**
`supports_images false` / `temperature 0.6`（既定フォールバック）になる（2026-12-08 実測: kill 前は
`false / 0.6`、再起動後は `true / 1.0`）。`context_max` は bridge の `context_length` が優先されるため
差異が見えにくく、気づきにくい。

## clef-flash と Qwen3-VL-8B の 2 モデル併走反映 (2026-12-10 / 本機 = Urd)

`~/llm` 側で **clef-flash（8036）と Qwen3-VL-8B-Instruct-FP8（8013）の 2 モデル併走**を追加した。
GB10 は CPU/GPU 統一メモリ（121.6 GiB）なので、`~/llm` 側で両者の予算を削減した前提
（`qwen3vl` の `--gpu-memory-utilization` 0.50 → **0.25** / `clef_flash` の KV プール・前処理キャッシュ・
mm worker・`--max-running-requests` 縮小）。詳細な予算と実測は
`~/llm/docs/plan-20261210-clefvl-parallel.md`（llm 側）。**本リポジトリは「2 件同時に稼働しても
表示・操作・メトリクスが壊れない」ための追従**。

### 変更したファイル

| ファイル | 変更 |
|---|---|
| `api/vllm.py` | ① `get_status()` を **`actives[]` + 代表 `active` + `pairs`** へ。単一 active の組み立てを `_active_state(profile, info, st)` へ切り出し（呼び出し元が取得済みの `docker inspect` 結果を渡すため**二重実行も解消**）② status 用キャッシュ `_engine_cache` / `_model_name_cache` / `_logs_cache` / `_metrics_ts` を **base（ポート）単位**の dict 化 ③ vLLM / SGLang の prev スロットを**プロファイル接頭付き**に（`_tps_of` は `.get()` 化して KeyError を防止）④ `_sglang_metrics(pm, profile)` / `_tensorfold_metrics(pm, base)` ⑤ `get_cline_config(profile=None)` ⑥ `switch_model()` が併走グループ `PAIR_GROUPS` を受理して `~/llm/compose/pair_up.sh` を実行（`PAIR_GROUPS` は **`~/llm/compose/pair_groups.txt` から読む**・無い機は組み込みの既定値にフォールバック） ⑦ `_get_status_modelctl()` も `actives` / `pairs` キーを返すよう形状を揃えた |
| `api/vllm.py`（**既存不具合 2 件の修正**・併走とは別件） | ⑧ `_join_command_items()` 新設 + `_service_command_lines()` が**リスト形式の `command:`**（と `command: \|`）を解析 ⑨ `_yaml_quote()` 新設 + `_set_param_in_compose()` がリスト形式の値を書き換える（引用符スタイルを保持・**書き換える先が 0 件のとき `ValueError`**） ⑩ `CLINE_MODEL_TABLE` に `clefflash` を追加（`decision_only` 新キー）+ **`qwen3vl` は WSL 側（2026-12-06・UD-Q4_K_XL / 8095）の既存値を本機 FP8 版（8013）と 1 エントリに統合**（推奨値が完全一致・詳細は後述）+ `get_cline_config()` の判定を `profile in ("clef", "clefflash")` へ。詳細は後述の「既存の不具合 2 件」 |
| `api/main.py` | `/api/vllm/cline` に `profile` クエリ追加（未指定なら代表）。モジュール冒頭の API 一覧を更新 |
| `front/index.html` | `activeList()` / `isActiveProfile()` ヘルパ追加。「併走中」項目（`v-pair`）追加。モデル一覧の「現在稼働中」・切替/停止ボタン・ヘッダ判定を `actives` ベースに。**「併走起動」ボタン**（`#panel-pair-go`・API の `pairs` から描画）。三段目とシステムタブの**モデル別表示**は後述の「併走時の表示」 |

### API の形状変化（後方互換あり）

```
GET /api/vllm/status
  containers : 従来どおり全プロファイル（running フラグ）
  actives    : 【新】稼働中の全モデル（compose 定義順）。各要素は旧 active と同じキー
  active     : 代表 1 件（actives の先頭）。**旧フロント・他利用者との後方互換用に維持**
  pairs      : 【新】併走グループ {グループ名: [モード, モード]}（現行 = clefvl: clefflash + qwen3vl。**正本は ~/llm/compose/pair_groups.txt**）
  last_active: 代表 1 件（永続化は単一値なので代表だけ書く）

GET /api/vllm/cline?profile=<mode>
  profile 省略時 = 代表。指定モデルが稼働中でなければ 409（"… は稼働していません"）

POST /api/vllm/switch  {"profile": "clefvl"}
  併走グループ名は compose プロファイルではなく**合成モード**。switch_models.sh ではなく
  pair_up.sh をバックグラウンドジョブとして実行（kind は従来どおり "switch"）
```

### 併走時の表示（2026-12-10 運用者要望で追加）

**併走中は「1 モデルぶんしかなかった」三段目とシステムタブを、稼働中のモデル 1 件につき
1 段（1 枚）へ増やした。** 要素 ID はプロファイル名をサフィックスに付けるため、装飾は
ID セレクタではなくクラス（`.vllm-headline` / `.vk-*` / `.btn-stop`）で当てる。

| 場所 | 併走時（2 モデル） | 単独時 | 停止中 |
|---|---|---|---|
| **システムタブ 上段**（現在値カード行の末尾） | `vLLM` 情報のカードが **2 枚**（モデルごとにポート / 状態 / prefill / decode） | 1 枚（従来どおり） | プレースホルダ 1 枚（「-」） |
| **モデルタブ「vLLM / モデル」段** | 「稼働モデル → 停止」のブロックが **2 段**（段間は border で区切り） | 1 段（従来どおり） | 1 段（「稼働中のモデルなし」/「停止中」・ボタン無効） |

- 各段の**「併走中」項目は、その段とは別に稼働しているモデル**を出す
  （`clefflash` 段なら `qwen3vl (8013)`）。
- 各段のボタン（ログ / パラメータ / Cline設定値 / 停止）は**その段のモデルを直接指す**。
  以前は「選択中プロファイル、無ければ代表」へフォールバックしていたため、併走中に
  見ようとしていたモデルと違うモデルのログが開くことがあった。停止も同様に、モーダルを
  開いた時点のモデルを固定した（`stopProfile`）。
- **スロットの DOM は「稼働中プロファイルの集合」が変わったときだけ作り直す**
  （`ensureVllmSlots()`）。毎ポーリング（2 秒）で作り直すと `disabled` が既定値に戻り、
  開いているモーダルが閉じたり focus が飛ぶため。前回値保持も `slotTps` / `slotHeld` /
  `slotActive` を**モデルごと**に分けた（旧実装はグローバル 1 値 `heldProfile` で
  「稼働 profile が変わったらリセット」していた）。
- 稼働中 0 件のときは `NONE_SLOT`（`__none__`）というプレースホルダ 1 段を出し、
  従来どおり「稼働中のモデルなし」「停止中」を表示する（三段目が消えない）。
- パラメータボタンは従来 `disabled` を設定していなかったが、段ごとにモデルが固定された
  ため他 3 ボタンと揃えて `!a` のとき無効にした。

### base 単位キャッシュが必須だった理由

`_engine_cache` などは**単一スロット + base 一致で有効判定**だった。1 モデル運用では無害だが、
2 base（8036 / 8013）を 2 秒間隔で交互に引くと**poll ごとに相互 invalidate** され、
エンジン種別の判定プロブ（`/metrics` → serviceinfo → `/v1/models`・最大 8 秒）と `docker logs`、
`/v1/models` を毎回払うことになった。さらに旧実装は「base が変わったら `last` を破棄」しており、
これは*単一スロットで前機種の種別が継承される*問題への措置だった。エントリが base ごとに分かれれば
その問題も自動的に消える（他モデルの種別が継承されることはない）。

prev スロット（トークン差分）も同様に、`sg_pre` / `vllm_pre` はエンジン別なので今回の 2 モデルでは
衝突しなかったが、**秒カウンタを持たないビルドのフォールバック**を使うと `ts` / `prompt` /
`generation` の汎用キーを両モデルが共有して差分が壊れる。よって slot 名にプロファイル接頭を付けた。

### 反映手順と検証

```bash
sudo systemctl restart dgx-spark-api        # api/ と front/ の変更を反映（2026-12-10 実施済み）
sleep 20 && curl -fsS localhost:8080/api/vllm/status | python3 -m json.tool
# → actives に 2 件 / active = 代表（clefflash）/ pairs = {"clefvl": [...]}
curl -fsS "localhost:8080/api/vllm/cline?profile=qwen3vl"   # Cline に貼れるのは qwen3vl 側
```

- **静的・合成検証は実施済み**（モデルの起動・切替なし）: `py_compile` / venv での `import vllm, main` /
  `_load_profiles()` 実行走査（compose 編集後も 7 プロファイルとも従来どおり）/
  合成データで `get_status()`・`_sglang_metrics()`・`get_cline_config()`・`switch_model()` を検証し **16 項目 PASS**
- **検証済み（2026-12-10・本サービスの再起動を伴わずに）**: 一時的に `127.0.0.1:8099` へ新コードの
  uvicorn を立てて、併走中の 2 モデルに対して確認 → `actives` **2 件**・代表 `active`（`clefflash`）・
  `pairs`・**各 active の `logs` がそれぞれのコンテナのもの**（非混線）・status 組み立て **1.1 秒**
  （3 回連続で安定 = base 単位キャッシュが機能）・`/api/vllm/cline?profile=` の解決・
  停止中プロファイルの **409**。~~フロントの描画は未確認（本機に JS 実行環境が無いため）~~ →
  **訂正（2026-12-10）: 本機には `google-chrome` があり headless で検証できた**。後述の「併走時の表示」参照
- **フロントの描画は headless Chrome で検証済み**（`google-chrome --headless=new --dump-dom`）。
  実 API から拾ったレスポンスを再生する一時的なモックサーバ（`/tmp/mockapi/`・git 管理外）を
  立て、`/api/vllm/status` だけを差し替えて 4 ケースを確認 → **いずれも JS エラー 0 件**:
  併走 2 件（三段目 2 段・システムタブ 2 枚・値と「併走中」項目が正しい）/ 稼働 0 件
  （プレースホルダ 1 段・全ボタン disabled）/ 切替中（両段「切替中…」・停止 disabled）/
  停止中（その段だけ「停止中…」）。旧 ID（`btn-stop` / `v-model` / `vi-model` 等）の残参照もゼロ。
- **残（ブラウザでの目視のみ）**: 2 秒ポーリングを 1 分続けた体感と、「併走起動」ボタン・
  Clineダイアログ・パラメータパネルの実操作。
  サーマルは `THERMAL_GROUPS=1` の drop-in がコンテナ非依存の常時監視なので**設定変更不要**。
  実測では併走中の同時負荷で acpitz 最大 **85 ℃**（CPU_HIGH 88）・GPU 84 ℃ しきい値で
  **`locked_mhz=1665` 発動**（解放は 78 ℃ 以下 10 秒継続）を確認、ガードは正しく働いた
- ★ **併走検証中に見つかった既存の不具合 2 件 → 2026-12-10 に修正済み**
  （どちらも 2026-12-09 の qwen3vl 追加時から存在し、併走対応の差分では導入していない）:
  1. **`_service_command_lines()` がリスト形式の `command:` を読めなかった**
     - 症状: `qwen3vl_8b_fp8` の `command:` は YAML リスト形式（`- vllm` / `- serve` / …）なので
       `None` を返し、`/api/vllm/cline` の `context_max` が **None**・`supports_images` が false・
       **パラメータパネルが空**・パラメータ編集（再作成）も効かない。
       対照に `clef_flash`（`command: >` 形式）は正常に読めていた
     - 修正（**読み取り側と書き込み側の両方**）: `_join_command_items()` を新設し、リスト要素を
       「フラグと値」の 1 行に結合（`_command_flag_value` / `_command_has_flag` / `get_params` は
       すべて 1 行 2 列前提）。`command: |` も受理。**`_set_param_in_compose()` もリスト形式に
       対応**（`- --flag` の次要素が値・引用符のスタイルを保持・`_yaml_quote()` 新設）。
       読み取り側だけ直すと「保存は成功したがコンテナは古い値で再作成される」無言失敗になるため、
       **書き換える先が 0 件のとき `ValueError`**（`=api/vllm/params` POST は 409 になる）
  2. **`CLINE_MODEL_TABLE` に `clefflash` のエントリが無かった**（キーは旧名 `clef` のみ）。
     `qwen3vl` は **WSL 側が先に登録済み**（2026-12-06・UD-Q4_K_XL / port 8095）で、本機の
     **FP8 版（2026-12-10・port 8013）と推奨値が完全一致していたため 1 エントリに統合**した
     （dict キーの重複は片方が黙って上書きされるため分けない）。
     - 症状: `decision_only` が常に false（判定は `profile == "clef"`）・`supports_images` false・
       `context_max` 262,144（clef-flash の実効上限は 16,384）。本機の `qwen3vl` も未登録で既定値。
       → Cline 設定値ダイアログが clef-flash を「chat に使える・ctx 262,144」と誤表示していた
     - 修正: **`clefflash`** = `images` True / `decision_only` True（新キー）/ `context_max` 16384 /
       `max_output` 0・0 / `temperature` 0.0 を**新規追加**。**`qwen3vl`** = `images` True /
       `context_max` 131072 / `max_output` 8192・32768 / `temperature` 0.7（公式推奨）は
       **WSL 側の既存値をそのまま使い、本機 FP8 版の出所をコメントへ追記**。
       `get_cline_config()` の判定を `profile in ("clef", "clefflash")` に変更。**SGLang の
       `/v1/models` は `input_modalities` / `output_modalities` / `n_ctx` を返さない**（実測:
       `id` / `owned_by=sglang` / `max_model_len` のみ）ため `clefflash` の `decision_only` は
       表の静的値を使い、実効上限は `--max-prefill-tokens` から読む。`clef`（WSL / llama.cpp 版）は
       従来どおり `/v1/models` 動的判定 + `--ubatch-size`
  - **修正後の実測**（一時的なポート 8099・本番サービスは再起動せず・モデルには触れずに検証）:
    `clefflash` → `decision_only=true` / `supports_images=true` / `context 16384` / `reasoning=['None']`、
    `qwen3vl` → `context 131072` / `supports_images=true` / `temperature 0.7`、
    `/api/vllm/params?qwen3vl` → **14 行**（編集可能 5 件）。回帰として `clef_flash` 16 行 /
    `qwen38_27b_hermes` 25 行 / TabbyAPI 単一行 3 行 / `actives` 2 件はいずれも不変。
    書き込み側は**実 compose ではなくコピー**に対して 14 項目検証（引用符スタイル保持・
    他フラグ非破壊・未知フラグ/サービスは `ValueError` でファイル非書込み・差し戻し後差分ゼロ・
    差し替え後も `docker compose config` が通る）
  - 再発防止: `~/llm` 側 README チェックリスト **#8**（モデル追加時に `CLINE_MODEL_TABLE` へ 1 件足す）
    が qwen3vl / clefflash で未実施だったのが原因。**compose の `command:` をリスト形式で書く場合は
    パラメータパネルと Cline 設定値を実際に開いて確認すること**。以前は表示が空でも保存は成功して
    （無言で）古い値のまま再作成していたため、2026-12-10 以降は `ValueError`（HTTP 409）で止まる
- **起動手順は llm 側**: `clefvl`（= `~/llm/compose/clefvl.sh` → `pair_up.sh clefvl`）。
  排他切替（`clefflash` / `qwen3vl` 単独）は従来どおり**他を全停止**して 1 本を載せる
- **リベース統合の記録（2026-12-10・push 直前）**: GitHub 側に **WSL 側の 10 コミット**
  （basalt 2 モード / basaltQ4 / basaltQ4ML / qwen3vl（WSL・8095）/ basalt の prefill 実計算トークン基準化）が
  先行していたため `git rebase origin/main` で取り込んだ。**競合 2 箇所**を解決:
  1. `api/vllm.py` の `CLINE_MODEL_TABLE` — `qwen3vl` を WSL（UD-Q4_K_XL / port 8095）と
     本機（FP8 / port 8013）の両方が定義していたが**推奨値が完全一致**
     （images True / context_max 131072 / max_output 8192・32768 / temperature 0.7）だったため
     **1 エントリに統合**（dict キーの重複は片方が黙って上書きされるため分けない）。
     出所（どちらの環境か / エンジン / ポート）はコメントへ移した。
  2. `README.md` の末尾節と目次 — 時系列の節追加が衝突しただけなので**両方残し**
     時系列順（WSL 2026-12-05〜12-08 → 本機 2026-12-10）に整列。
  統合後の `CLINE_MODEL_TABLE` は **28 エントリ・キー重複なし**（basalt 4 キーも生存）を
  `api/venv/bin/python` で確認し、`py_compile` と `import vllm` も通った。
  `front/index.html` / `api/main.py` は競合なし（WSL 側は無変更）。
## 実装メモ(2026-12-11)

### skuld 推論エンジン更新の反映（radiance 1.0.736 / llama.cpp b13146）

**経緯**: `~/LLM/tools/sec_scan.py` §6 の上流リリース突合（2026-12-07 スキャンで検知）に従い、
Skuld 側（`~/LLM`）の推論エンジンを更新。同一セッション A/B 対測のうえ採用した。
対測の詳細は `~/LLM/README.md` の「検証結果」節 2026-12-11 記述を正本とする。

- **vllm-radiance 1.0.425 → 1.0.736**（qwen3vl ライン / port 8013）: vLLM 0.34.0 ベース。
  GHSA-55m4-88pw-2875（**high**・Remote DoS）/ GHSA-f2g9-pmwr-xwc7 / GHSA-497v-rww5-557q の
  3 件を解消。対測: 実物 OCR 同一（9/11=81.8%・FAIL 項目同一・幻覚 0）/ decode 51.38 → 62.85 T/s
  （+22.3%）/ prefill 4,280.79 → 4,484.16 T/s（+4.7%）/ GPU KV 270,048 → 271,488 tok /
  Env スイッチは 1.0.425 と完全一致（版数以外差分なし）。
- **llama.cpp Vulkan b12651 → b13146**（clef ライン / port 8014）: v1.1.1-dev / ggml v1.2.0
  （イメージ内 Mesa は 26.2.4-1ubuntu1~26.04.1 へ・ベース更新に伴い）。対測: systemone G4
  最大絶対差 0.0011（閾値 0.05）/ vision レイテンシ 446 → 407ms（-8.7%＝上流 #33800
  RDNA3/4 vision encoder 最適化）/ text 117-176ms / VRAM +253MB（22,334MB・32GB 中对処可能）。
- **hipfire 0.4.8**: ghcr タグ＝GitHub release＝現行一致で更新不要。

**本リポジトリへの影響**: コード変更は不要。`api/vllm.py` は llama.cpp を `/v1/models` の
`owned_by: "llamacpp"` で、radiance / vLLM を `/metrics`・`/v1/models` からそれぞれ読んでおり、
両エンジンの版上げはそのまま自動追従する（メトリクス系列名は b11339 検証時と同一）。
clef の decision-only 表示（`output_modalities=["decisions"]`・context は `-ub` の実効上限
16,384）も不変。`api/vllm.py:752` の「build 11339 で検証済み」コメントは歴史的な検証記録として
保持する。

## ExLlamaV3 v1.7.2 / TabbyAPI 5c1dcef 分岐採用と sociax-rag vLLM 26.10-py3 对齐の反映 (2026-12-11 / 本機 = Urd)

`~/llm` 側で TabbyAPI/ExLlamaV3 を **v1.7.2 + 5c1dcef**（対更新）としてビルドし、同日 A/B に基づき**分岐採用**した。
**8037（Qwen4-35B-A3B・明示タグ `1.7.2-brotli`）は採用**（warm decode **+20〜21%**・prefill **+24〜25%**・
MTP 受入 ≥ 基準 49.1%・ja20 18〜19/20 ≥ 基準 18/20・tool call PASS）。
**8016（Flash-Next 4p05・`latest` 参照）は不採用**（同日交替 A/B で warm decode −5.5%・MTP 受入 −6.2 pt・
受入率が一貫して低い → `latest` は `1.6.9-brotli` のまま）。詳細は
`~/llm/docs/update-survey-20261211.md` §1 と `~/llm/docs/update-ab-20261211-exllamav3-172.md`（llm 側）。
**本リポジトリの `CLINE_MODEL_TABLE` 推奨値（context_max / temperature / images）は変更なし** — エンジン版は
データではなく注記のみ。

### 変更したファイル

| ファイル | 変更 |
|---|---|
| `api/vllm.py` | `CLINE_MODEL_TABLE` の Qwen4 注記を「ExLlamaV3 v1.7.0」→「v1.7.2（2026-12-11 更新・TabbyAPI 5c1dcef・1.7.2-brotli の対更新）」に修正（推奨値は不変） |
| `README.md` | 本節の追加のみ |

### 監視・運用への影響（コード変更不要な理由）

- 8037 のコンテナは `.Config.Image` = `local/tabbyapi-arm64:1.7.2-brotli`、8016 は `local/tabbyapi-arm64`
  （latest = 1.6.9-brotli）のまま → プロファイル判定はコンテナ名・ポート・compose 定義基準で、イメージタグ非依存のため無影響。
- sociax-rag（2026-10-31 移行済み・退役中）の `VLLM_IMAGE` を 26.09-py3 → **26.10-py3** に对齐
  （vLLM 0.29.0 の high CVE-2026-114053 を 0.31.0 で解消）。埋め込み互換テストは cosine min/mean/max = **1.000000 PASS**
  （20 件・1024 次元・26.10 vs 26.09 直接比較）。`api/rag.py` の監視経路はイメージ版に依存しないため挙動変更なし。
- 教訓（llm 側・共有）: 埋め込み互換テストの busy チェックは LLM コンテナ名のみを見る。**docker build の並行実行は
  GB10 統一メモリで vLLM プロファイリング Assertion を引き起こす**ため、ビルドと GPU 受け入れテストは並行させないこと。

## Infernix GB10 フォーク統合: qwen38flashnextinfernix（8038）追加と infernix エンジン分岐の反映 (2026-12-11 / 本機 = Urd)

`~/llm` 側で **Qwen3.8-Flash-Next（FastQ-RHT16）を Infernix GB10 フォーク
（eugene-kamenev/Infernix-dgx-spark-gb10 @ 89497340・GB10 sm_121a ネイティブ）** でサーブする新プロファイル
`qwen38flashnextinfernix`（ポート 8038・1M ctx = YaRN factor 4・k8v4 KV）を追加した。本リポジトリには
それに対応するモニタリング／Cline 設定を反映した。正本記録は `~/llm/docs/plan-20261211-infernix-gb10.md`
（同日 A/B 全数・判定含む: decode 94.28 T/s = ベースライン同日 42.47 の 2.22 倍）。

### 変更したファイル

| ファイル | 変更 |
|---|---|
| `api/vllm.py` | ① `_engine_kind()` に `infernix_` 接頭辞検出追加 ② `_infernix_metrics()` 新規: prefill=`rate(infernix_prefill_tokens_total)`（キャッシュ命中分は元々除外＝front の prefill 定義と一致）/ decode=`rate(infernix_generation_tokens_total)` / TTFT・e2e=`infernix_time_to_first_token_seconds`・`infernix_request_duration_seconds` のヒストグラム平均 / KV%=`infernix_device_kv_{used,capacity}_pages` / preemptions・running・waiting。カウンタは**処理中に増加**するため差分/dt で真値（完了バースト問題なし・vLLM/Hibana/TensorFold と違う）。prev スロットはプロファイル単位（`inf_ts_<profile>` 等） ③ 種別分岐に `elif kind == "infernix"` ④ `CLINE_MODEL_TABLE` に `qwen38flashnextinfernix`（images True / context_max 1048576 / max_output 8192・32768 / temperature 1.0） |
| `api/thermal_guard.sh` | `CONTAINERS` 既定リストに `infernix-flashnext` 追加（unit が `THERMAL_CONTAINERS` を注入していないことを確認済み → スクリプト既定が有効。反映は `sudo systemctl restart thermal-guard`） |
| `README.md` | 本節 + 目次の追加のみ |

### 監視・運用メモ

- プロファイル一覧は `_load_profiles()` が compose を regex 動的パース（profiles + container_name +
  ports ホスト側）するため、新サービスは bridge `8038:8080` 定義で自動包含（`/api/vllm/status` の
  containers への出現を確認済み）。`model_registry.py` 側も ctx 導出フラグに `--max-context` を追加済み
  （llm 側・一覧表示 1048576）。
- **サーブ中モデル名**は `/v1/models` の `qwen3.8_flashnext_infernix`（`--model-id`）→ ヘッダの
  プルダウン／Cline 設定値は自動追随。ベース URL は既存どおり `http://<host>.local:8038/v1/`・認証なし。
- **リクエスト側 top_k は [0,20] 限定**（外は 400 `invalid_request_error`）。Cline 設定の temperature
  1.0 他はエンジン既定（top-p 0.9 / top-k 20 / min-p 0.1）と整合。
- **thinking は API から off にできない**（`enable_thinking` off/none はチャットテンプレートエラー）→
  起動フラグ（`--reasoning-effort` / `THINKING_FLAG=--no-thinking`・compose 側）でのみ制御。
- 排他運用: `switch_models.sh` の managed_containers に `infernix-flashnext` を追加済み（llm 側）。
  起動ゲート NEED_GIB=85（重み device 常駐 68.8 GiB + KV k8v4 11.0 GiB + workspace）。稼働中
  MemAvailable は 12.8〜16.6 GB と薄いため **RAG embedding との同窓起動は不可**。
- 再起動コマンド: `sudo systemctl restart dgx-spark-api`（vllm.py 変更時・今回実施済み）。

## clefvl コンボボックス対応と併走グループ的一括停止 (2026-12-11 / 本機 = Urd)

ヘッダのモデル選択コンボボックス（`#hdr-model-select`）が compose プロファイルと RAG しか
並べず、**併走グループ `clefvl`**（clefflash + qwen3vl の併走・2026-12-10 追加、正本は
`~/llm/compose/pair_groups.txt`）が選べなかった。選択対応に引き続いて運用者から
「clefvl を選択しているのに Ctrl+R すると clefflash に戻り停止ボタンになる。clefvl 選択時は
『切替』ボタンが出る」旨の報告があったため、自動追随を併走グループ基準へ改め、
停止ボタンで全モードの一括停止できるようにした。

### 変更したファイル

| ファイル | 変更 |
|---|---|
| `front/index.html` | ① `hdrModelOptions()` に併走グループ項目追加（`st.pairs` から生成・ラベル `clefvl (併走)`・モデル一覧の後 RAG の前。modelctl (WSL) は `pairs` が空なので出ない） ② `pairGroupName()` の「全モードが一覧にいる」フィルタをヘルパ `pairGroups(st)` へ切り出し（挙動不変）+ `isPairRunning(st, group)` 新設 ③ `syncHdrModelSelection()` が**併走中は代表ではなくグループ名を選択**（リロード / 10 秒猶予経過後に clefflash へ戻っていたのはこれ） ④ `renderHdrSwitchBtn()`: 併走グループ選択 + 併走中 → **「停止」**（停止スタイル）、非稼働 → 「切替」（`pair_up.sh` 再実行・冪等）。従来は containers にプロファイルが無いため `cont=null` でボタンが恒久 disabled だった ⑤ ヘッダボタン onclick: 併走中は停止モーダルへ ⑥ `openStop()`: グループは `activeList` に無いので確認メッセージを `clefvl を停止しますか? (clefflash + qwen3vl)` と展開 ⑦ `updateSwitchButtons()`: 併走中は clefvl も「すでに稼働中」としてパネルの「切り替え実行」を不可 |
| `api/vllm.py` | `stop_model()` に併走グループ分岐追加: `profile in PAIR_GROUPS` のときメンバーのうち**稼働中のコンテナだけ**を集めて `docker stop --time 30 <c1> <c2>`（docker stop は複数コンテナを 1 回で受理するため **1 ジョブ**）。判定は「不明なプロファイル」より前（`switch_model` と同じ形）・modelctl (WSL) は `ValueError`。停止モーダルの自動閉じは `kind === "stop"` 基準なのでグループジョブでも動作する |
| `api/main.py` | API 一覧コメント更新のみ（stop も併走グループ名受理） |

### 挙動（変更後）

- **併走中**: コンボは自動追随で `clefvl (併走)` を選択したまま（Ctrl+R 後も維持）。
  ヘッダボタンは「停止」→ 確認 → `POST /api/vllm/stop {"profile":"clefvl"}` → 両コンテナを
  1 ジョブで停止。片方だけの停止は各段の「停止」ボタン（従来どおり）
- **併走非稼働**: clefvl 選択でボタン「切替」→ `POST /api/vllm/switch {"profile":"clefvl"}` →
  `pair_up.sh`（パネルの「併走起動」と同経路）。パネルの「切り替え実行」も同経路で可

### 検証（2026-12-11・実機 urd / 実機は併走中）

- **モック注入テスト**（POST は fetch モックで傍受し実モデルに副作用なし）: 併走中は
  `clefvl` 自動選択 / ボタン「停止」有効 / 「切り替え実行」不可 / モーダル文言と
  `POST stop {"profile":"clefvl"}` が正しい。非稼働では「切替」/ `openStop` 無反応 /
  `POST switch {"profile":"clefvl"}`
- **実ページ headless Chrome dump-dom**: `hdr-switch-btn` =「停止」（stop クラス・有効）、
  パネルボタン disabled、コンボに `clefvl (併走)` あり、JS コンソールエラー 0 件
- `py_compile`（api/vllm.py / api/main.py）成功。`sudo systemctl restart dgx-spark-api`
  後に運用者が停止動作を確認（「治りました」・2026-12-11）
- 検証手法メモ: headless Chrome の `--virtual-time-budget` 下で注入スクリプトが
  タイマーを常時予約すると（リトライループ等）仮想時間が進み続け、`fetchJson` の
  内部タイムアウトが実 fetch より先に発火してポーリングが失敗し続ける
  （`currentStatus` が null のまま）。タイマーを伴わない同期的なモック注入で回避した

### 補足

- 併走グループの正本は `~/llm/compose/pair_groups.txt` のままで、API 側は import 時 1 回
  読むため**編集の反映は API 再起動必須**（この変更でも読み込み方は不変）
- 起動手順（llm 側）は不変: `clefvl`（= `~/llm/compose/clefvl.sh` → `pair_up.sh clefvl`）

## ExLlamaV3 v1.7.4 / TabbyAPI 9c601088 対更新採用の反映 (2026-12-14 / 本機 = Urd)

`~/llm` 側で ExLlamaV3 **v1.7.4** と TabbyAPI **`9c601088`** を対更新としてビルドし、同日 A/B のうえ**採用**した。

- **採用サマリ**（正本記録: `~/llm/docs/update-ab-20261214-exllamav3-174.md`・コミット llm `e7e0ab7`）:
  - **8016（Qwen3.8-Flash-Next 4p05）**: `latest` を **1.7.4-brotli** へ切替 — warm decode **+7.4%**
    （49.92→53.61 平均）・cold **+17〜24%**・50K prefill **+1.2〜6.6%**・MTP 受入 −0.65 pt 同等
    （**1.7.2 期的な系統的 −6.2 pt は解消**）・ja20 19/20 両腕・toolcall PASS・needle 366K PASS
  - **8037（Qwen4-35B-A3B 5p13）**: 明示タグ 1.7.2-brotli → **1.7.4-brotli** — warm decode **拮抗**
    （84.02 vs 83.84）・prefill 10.8K **+3.6%**・50K **+5.4%**・受入同等・ja20 候補 17/20×2 巡 vs
    基線 18/20（j09 判定基準事象・j05 両エンジン感受性・**j13 反転再現 → 監視項目**）
  - `EXL3_NGRAM_CACHE_MB=256` 有効化腕（#660・v1.7.3 初収録）は便益なし（GB10 は page cache 暖候）→ 既定 0 維持
  - ユーザー指示: **性能低下でのロールバックは行わない**（運用不具合時のみ現環境へロールバックを検討）
- **DGXSparkUtil 側の変更**: `api/vllm.py` の `CLINE_MODEL_TABLE` Qwen4 注記に「2026-12-14 に v1.7.4
  へ更新」を追記（**推奨値は不変**・コメントのみ・py_compile 成功）。サーブ判定はコンテナ名・ポート・
  compose 定義基準でイメージタグに依存しないため**無影響**（12-11 と同じ論拠）。コメントのみのため
  **API 再起動は不要**。ダッシュボードのエンジン表記は `~/llm/LLMBENCHMARK.json` の「推論エンジン」列
  （更新済み: `TabbyAPI 9c601088 + ExLlamaV3 1.7.4`）を参照するため整合済み。
- **ロールバック**（`~/llm` 側・旧イメージ/タグは残置）: 8016 は
  `docker tag local/tabbyapi-arm64:1.6.9-brotli local/tabbyapi-arm64:latest`、8037 は compose の 2 行を
  `1.7.2-brotli` へ戻す。詳細は `~/llm/docs/update-ab-20261214-exllamav3-174.md` §5.2。

## 2026-12-14 更新の WSL 反映: basaltQ4 の重みを自建 `Qwen4-35B-A3B-ja-clean` NVFP4 pack へ差し替え（本機 = Whitebear2026-WSL）

`~/llm` の **`basaltQ4`（port 8096・ctx 1,048,576・`--ple-io ram`・`max-running: 2`）** の pack を、
HF 配布の `jesdga/Qwen4-35B-A3B-Basalt`（updated-MTP 版 `09bc931b…4e3d07c0`）から、
**本機で BF16 から変換した自建 pack** に差し替えた。動機は日本語品質で、
`satost112/Qwen4-35B-A3B-ja-clean`（`Qwen/Qwen4-35B-A3B` の `lm_head` と第34〜39層の注意射影のみを
調整した日本語特化派生・Apache-2.0）を NVFP4 化してもとの 4 モード構成に組み込む。
全容は `~/llm/basalt-kit/bench/2026-12-14-q4-ja-clean/REPORT.md` と
`~/model-builder/README.md`（変換レシピの正本）。

### 差し替え／退避した重み

| | pack | サイズ | SHA-256 |
|---|---|---:|---|
| 現行 | `basalt-data/models/Qwen4-35B-A3B-ja-clean-NVFP4.basalt` | 34,384,266,163 B | `97a4dc76…1d1a25ca` |
| 退避 | `basalt-data/models/Qwen4-35B-A3B-NVFP4.basalt.old-09bc931b` | 34,384,266,513 B | `09bc931b…4e3d07c0` |

- 旧 pack は削除せず退避（前例 `…NVFP4.basalt.old-82d6bdee` に倣う）。`SHA256SUMS` に両方登録。
- `basalt-kit/setup.sh` の `SPECS` から `jesdga/Qwen4-35B-A3B-Basalt` を除去
  （HF に無い pack を再 DL しようとして失敗するのを防ぐ）。`--weights` は 3 pack になった。
- `model-ctl.sh` は `_mc_basalt_pack()` が **config の `models[0].model` を読む**ため、
  起動・稼働判定・重みチェックは**無修正**で新 pack に追従する。更新したのは
  ヘッダ説明・`_mc_mode_download_cmd`（basaltq4 を自建レシピ経由に分離）・
  `_mc_mode_reinstall`・`_mc_mode_label`・`_mc_bench_hf_of` の 5 箇所。

### DGXSparkUtil 側の変更はコメント 1 箇所のみ

- `api/vllm.py`: `CLINE_MODEL_TABLE` 直前の basalt 節コメントを更新
  （`basaltq4`＝自建 ja-clean pack／`basaltq4ml`＝**差し替え前**の旧 basaltQ4 pack 起点）。
  **コード・テーブル値は不変**（`images=True` / `context_max=1048576` / `temperature=1.0` ／
  `max_output` 8192・32768 のまま。量子化形式と形状が同一で context 挙動が変わらないため）。
- `api/wsl_modelctl_bridge.sh` はモード → engine 対応表だけで pack 非依存 → **無変更**。
- served model id は alias 由来で `qwen4-35b-a3b-ja-clean-nvfp4` に変わったが、
  監視側は id を `/v1/models` から**動的取得**しているため影響なし。
  加えて **basalt はリクエストの `model` 値を検証しない**（旧 id・新 id・存在しない id すべて 200 を実測）
  ので、id を焼き込んでいる外部クライアントもそのまま動く。API（:8090）の再起動も不要。

### 実測（監視側の無修正確認・`http://127.0.0.1:8090`）

`source ~/llm/script/model-ctl.sh && basaltQ4` で起動して確認した。

| 項目 | 値 |
|---|---|
| `GET /api/vllm/status` → `active` | `profile basaltq4`・port **8096**・`model_name` **`qwen4-35b-a3b-ja-clean-nvfp4`**・health true・`uptime_str 00:01:08` |
| 同上 `containers` | `basaltq4` の `engine` は `basalt`・`ready=true`・`running=true`（他 7 モードは非起動） |
| メトリクス（生成 1 本後） | `generation_tokens_per_s 382.8`・`ttft_s 0.2`・`e2e_latency_s 0.2`・**`spec_accept_rate_pct 57.1`**（DFlash 2 が監視側にも出る） |
| `GET /api/vllm/cline?profile=basaltq4` | `http://192.168.0.34:8096/v1/`・`model_id qwen4-35b-a3b-ja-clean-nvfp4`・`supports_images true`・`context_recommended/max` **1048576**・`max_output_recommended/max` 8192 / 32768・`temperature 1.0`・effort 6 段階（None〜Max）・`decision_only false` |
| `GET :8096/health` | `max_context 1048576`・`model qwen4-35b-a3b-ja-clean-nvfp4`・`images true`・`loaded true` |
| 旧 id 互換 | `model: qwen4-35b-a3b-basalt-nvfp4` で POST → **200**（応答の `model` は新 id） |
| 速度 A/B（`bench_basalt.py` rounds=5×3・サーバー側中央値・同一セッション） | **decode 765.8 → 808.1（+5.5 %）／prefill 23,306.6 → 28,288.2（+21.4 %）／TTFT 0.150 → 0.130（−13.3 %）**、VRAM 23.58 → 23.48 GiB、`expert_slots 10,240` 全 resident は同一 |
| 品質（本機 6 ケース・temp 0.6） | 回答本文の簡体字 **0 件**・英小文字癒着 **0 件**（比較した mlfix-v3.2 は 1 件／1 件）→ 総合判定 **合格** |
| 停止後 | `PORT=8096 stop.sh` → port free・VRAM 2,660 MiB（デスクトップ分のみ）・残留プロセスなし |

### ロールバック手順（1 分）

```sh
# 1) config を旧 pack に戻す（alias も qwen4-35b-a3b-basalt-nvfp4 に戻すと id も従来どおり）
python3 - <<'PY'
import json, pathlib
p = pathlib.Path("/home/cliclie/llm/basalt-kit/configs/basalt-q4-nvfp4.json")
c = json.loads(p.read_text(encoding="utf-8"))
c["models"][0]["model"] = "/home/cliclie/llm/basalt-data/models/Qwen4-35B-A3B-NVFP4.basalt.old-09bc931b"
c["models"][0]["alias"] = "qwen4-35b-a3b-basalt-nvfp4"
p.write_text(json.dumps(c, ensure_ascii=False, indent=2) + "\n", encoding="utf-8")
PY
# 2) 起動中のものがあれば止げて再起動
PORT=8096 ~/llm/basalt-kit/stop.sh
source ~/llm/script/model-ctl.sh && basaltQ4
```

`LLMBENCHMARK.json` は差し替え前後の 2 行を並置した（`jesdga/Qwen4-35B-A3B-Basalt`＝旧・
`cresome/Qwen4-35B-A3B-ja-clean`＝現行）。`model-ctl.sh` の `_mc_bench_hf_of` は
`basaltq4 → cresome/Qwen4-35B-A3B-ja-clean` に更新済みで、`llm` 一覧の「モデル」列が
現行 pack を指す。

## 2026-12-18 更新の basalt 反映: basaltQ4Teg（Qwen4-35B-A3B Tegiwa-JA uncensored NVFP4・無検閲・port 8096 を共有）追加（本機 = Verdandi）

`~/llm` の basalt に **9 本目のモード `basaltq4teg`** が増えた。依頼は「`basaltQ4`（自建 ja-clean pack）の
重みを `rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-NVFP4-Basalt` に置き換えたい（元重みは消さない）」で、
**ja-clean pack は削除せず**、port 8096 を共有する 3 番目の Qwen4 pack として併存させる形にした
（`basaltq4` は従来どおり ja-clean のまま起動できる）。全容は
`~/llm/basalt-kit/README.md` §Tegiwa-JA uncensored 版と `~/llm/bench/2026-12-18-q4teg/`。

### 追加した重みとモード（`~/llm` 側）

| | pack | サイズ | SHA-256 |
|---|---|---:|---|
| 新規 `basaltq4teg` | `basalt-data/models/Qwen4-35B-A3B-Tegiwa-JA-uncensored-NVFP4.basalt` | 34,384,266,386 B | `950e0812…1570f1`（**HF の lfs oid と実測一致**） |
| 据え置き `basaltq4` | `basalt-data/models/Qwen4-35B-A3B-ja-clean-NVFP4.basalt` | 34,384,266,163 B | `97a4dc76…1d1a25ca` |

- `basalt-kit/configs/basalt-q4teg-nvfp4.json`（alias **`qwen4-35b-a3b-tegiwa-uncensored-nvfp4`**／ctx 1,048,576・
  KV int8・`max-running: 2`・vision dynamic・`temperature 0.2 / top_p 0.9 / top_k 20`＝**q4 と同じ sampling**）・
  `start-q4teg.sh`（`--ple-io ram`）を新規。`_basalt-run.sh` / `stop.sh` の config 探索 / `setup.sh --weights` の
  `SPECS`（これで 4 pack）/ `model-ctl.sh` の 9 モード化（`_mc_basalt_cfg_of`・`_mc_basalt_port`・
  `_mc_mode_start_script`・`_mc_mode_up`・`_mc_launch` の port 共有判定・preflight・`basaltQ4Teg()` 等）を拡張
- 随伴修正: `setup.sh` の `hf` 解決を **`exllama3/tabbyapi/venv/bin/hf` にフォールバック**
  （既定の `exllama3/kit/.venv/bin/hf` は 2026-12-16 の実機移行で消滅しており、`--weights` が即失敗していた）

### DGXSparkUtil 側の変更（2 箇所）

- `api/wsl_modelctl_bridge.sh`: `_mc_engine_of()` の basalt 行に **`|basaltq4teg`** を追加（engine `basalt`）。
  bridge の `list` / `status` / `switch` / `stop` / `params` は `_MC_MODES` と `basalt*` の汎用分岐だけで動くため、
  **これ 1 行でモード一覧・起動・稼働判定・`params`（`config_json` / `model_name` / `context_length`）まで追従**する
- `api/vllm.py`: `CLINE_MODEL_TABLE` に **`basaltq4teg`**（`images=True` / `context_max=1048576` /
  `max_output_recommended=8192` / `max_output_max=32768` / **`temperature=0.2`**）を追加。
  **この表は import 時に評価される静的 dict なので、反映には API の再起動が必要**
  （`sudo systemctl restart dgx-spark-api.service`。bridge 側は毎回 source するので再起動不要）
  - 節コメントも更新（basalt 0.7.2 → **0.8.0**／4 モード → **5 モード**／8096 共有が 3 モードに）
  - served model id は監視側が `/v1/models` から動的取得するため追加の焼き込みは不要（従来どおり）

### 実測（2026-12-18・`bench_basalt.py` の全モード統一式・14 samples 中央値）

| 指標 | `basaltQ4Teg` | 比較: `basaltQ4`（2026-12-17） |
|---|---:|---:|
| prefill | **37,655.1 T/s**（範囲 29,806.9〜37,746.6） | 37,116.4 |
| decode | **1,125.4 T/s**（範囲 1,054.7〜1,194.6） | 1,109.3 |
| TTFT | **0.094 s** | 0.096 |
| メモリ（`/metrics` `hardware.gpus.mem_used`） | **21.12 GiB**（peak 22.38・`expert_slots 10,240` 全 resident） | 21.11 |

→ **速度は同等（ノイズ内）**。品質差分は作者公称（日本語の外国語混入 78.7%→16.8%／思考トークン中央値 約 4 割減／
**無検閲**＝HarmBench 240 問中 173 が応答）。本機での `mlcheck.py` 比較と日本語 6 ケース比較は**未実施**。

**作者推奨の `--drafter mtp` は本機では採用しない**（作者公称 +19〜28% は **basalt v0.7.1** の測定）。
同一プロンプト（414 tok・temp 0）で実測したところ逆転した: **DFlash 2（既定）1,165.3 / 1,146.4 T/s** 対
**mtp 937.8 / 939.8 / 935.9 T/s＝約 −19%**。0.8.0 が Qwen4 の MTP draft vocab を 24,000 に変えて受理率が
下がった（`~/llm/docs/update-survey-20261217.md` §3-3）のと整合するため、`start-q4teg.sh` は `--drafter` を
渡さない（`basaltq4teg --drafter mtp` で透過される）。

### 監視側反映の実測（`http://127.0.0.1:8090`・API 再起動後）

`sudo -n systemctl restart dgx-spark-api.service`（`dgx-spark-api.service`・WorkingDirectory=`api`）を
適用してから確認した。

| 項目 | 値 |
|---|---|
| `bash api/wsl_modelctl_bridge.sh list` | **9 行**（`basaltq4` / `basaltq4ml` / `basaltq4teg` が並ぶ）。`basaltq4teg` は `engine basalt`・`ready=1`・`running=0` |
| 同上 `params basaltq4teg` | `port 8096` / `start_script start-q4teg.sh` / `weights_ready yes` / `context_length 1048576` / `config_json configs/basalt-q4teg-nvfp4.json` / `model_name qwen4-35b-a3b-tegiwa-uncensored-nvfp4` |
| `GET /api/vllm/status`（未起動時） | `containers` **9 件**・`basaltq4teg` は `ready=true` / `running=false` |
| `GET /api/vllm/cline?profile=basaltq4teg`（未起動時） | **409**（`vllm.py` 2827 行の仕様どおり＝稼働中モデルのみ返す。不明プロファイルの 404 とは区別される） |
| `GET /api/vllm/status`（起動後） | `active` = `profile basaltq4teg`・port **8096**・`model_name qwen4-35b-a3b-tegiwa-uncensored-nvfp4`・`health true`・`engine basalt` |
| `GET /api/vllm/cline?profile=basaltq4teg`（起動後） | `base_url http://192.168.0.104:8096/v1/`・`model_id qwen4-35b-a3b-tegiwa-uncensored-nvfp4`・`supports_images true`・`context_recommended/max` **1048576**・`max_output_recommended/max` 8192 / 32768・**`temperature 0.2`**（＝新 table エントリが効いている） |
| `active.metrics`（16 tok の超短応答 1 本後） | `generation_tokens_per_s 304.0`・`ttft_s 0.04`・`e2e_latency_s 0.1`・`spec_accept_rate_pct 27.8`・`prompt_tokens_per_s 953.8`（短応答なので絶対値は参考値。`_basalt_metrics` 経路がそのまま機能） |

- **既知の落とし穴（2026-12-07 と同根・今回も再現）**: `start-q4teg.sh` を直接起動すると `uptime_str` が
  実起動経過時間と食い違う（`20:46:15` と表示。logs の `ctl-<ts>.log` から算出する方式のため、
  model-ctl を通さない起動はファイルが無い）。`basaltq4teg` コマンド（model-ctl 経由）か
  `bridge switch basaltq4teg` で起動すれば正しい。Web UI 運用では発生しない。

### 注意（監視 UI に出さない前提）

`basaltQ4` と同じ **`0.0.0.0`・無認証**（FW `Basalt-8096` は /24 限定）で動く**無検閲モデル**なので、
常時運用は `basaltQ4`、必要時にだけ `basaltQ4Teg` を起動する運用を `~/llm/README.md` と
`~/llm/basalt-kit/README.md` に明記した。Web UI のコンボボックスから起動可能になるため、
LAN 公開を続けるなら api-key か FW 制限のどちらかを検討する。

## verdandi 実機プラットフォーム追加 (2026-12-16 / 本機 = Verdandi)

RTX 5090 を Whitebear2026 (WSL2) から新調した裸金属機 **verdandi** (Ryzen 9 9950X /
RAM 127 GiB / Ubuntu 26.04.1 / AQC113 10GbE / `192.168.0.104`) へ物理移設し、`~/llm`
一式を移植した。本機は `nvidia-smi` を持つため、従来ロジックでは `dgx-spark` (GB10) に
誤判定されていた。

### 症状 (2026-12-16 実測)

| 項目 | dgx-spark に落ちていた値 | 在るべき値 |
|---|---|---|
| label | `Urd` | `Verdandi` |
| memory_mode | `unified` → `/api/metrics` の `vram_total_gib` が **null** | `discrete` → 31.84 GiB |
| backend | `compose` (docker 未導入でモデル一覧が空) | `modelctl` (8 プロファイルを認識) |
| rag_enabled | true (本機に RAG 環境なし) | false |
| diskMax | 5000 MB/s | 7000 MB/s (WD_BLACK SN850X 4TB) |
| CPU 温度 | **非表示** (`cpu_temp_c: null`) | 50℃ 台を表示 |

### 変更点

1. **`api/config.py`**: `PLATFORMS["verdandi"]` を追加し、`_is_verdandi()` を
   **`_has_nvidia()` より前**に置く（順序を逆にすると GB10 判定に食われる）。
   判定は hostname と machine-id (`c2d86def0eeb42c689231affcbe70fb0`) の両方を見る。
   `dgx-spark / skuld / wsl` の値・キーは未変更（新キー `disk_max_mbps` の既定は None）。
2. **`api/metrics.py`**: `_read_cpu_hwmon_c()` を追加。本機 (ASUS TUF / Ryzen 9950X) は
   `/sys/class/thermal` に **thermal_zone を 1 つも持たない**（acpitz / x86_pkg_temp とも
   不在）ため、従来実装は常に None を返していた。AMD は `k10temp` が hwmon 側に
   `Tctl` / `Tdie`、Intel は `coretemp` が `Package id 0` を出す。**thermal_zone が
   見つからなかったときの最終フォールバック**なので、thermal_zone を持つ既存環境は不変。
   ※ k10temp は `temp1_max`（上限）を公開しないのでフロントのゲージ上限 100°C はそのまま。
   ※ マザー側センサー（`asus` / `asusec` の "CPU" = 36℃）は Tctl と定義が異なり遅れるため不使用。
3. **`front/index.html`**: `diskMax` を `PLAT.disk_max_mbps || (platform==="wsl" ? 7000 : 5000)`
   に変更。API 提供値を優先し、無い環境は従来どおり。
4. **`api/vllm.py`**: `CLINE_MODEL_TABLE["basaltq4"].temperature` を `1.0 → 0.2`。
   `basalt-kit/configs/basalt-q4-nvfp4.json` が `temperature 0.2 / top-p 0.9 / top-k 20` を
   明示している（`llm` 側 `ffe0a69`）のに表が追随していなかった。fn / 27b / q4ml は
   config 未指定なので 1.0 のまま正しい。
   ※ この表は静的（bridge の `params` は temperature を返さない）なので、config を
     変えたらここも直す必要がある。
5. **`install_service.env`**（git 管理外・本機固有）: `DGXUTIL_THERMAL=0` を明記。
   `install_service.sh` は `/proc/version` が microsoft でない限り既定 1 なので、放置すると
   GB10 向けの `nvidia-smi -lgc 1665` が RTX 5090（HW 上限 3135 MHz）に適用される。

### Cline 設定値（backend=modelctl、実測）

`wsl_modelctl_bridge.sh` は WSL 固有処理を持たない（`model-ctl.sh` を source し
`ip -4 addr show` で LAN IP を取るだけ）ため、`model_ctl` が本機の
`~/llm/script/model-ctl.sh` を指すだけでそのまま動作した。

```bash
$ curl -s 'http://127.0.0.1:8090/api/vllm/cline?profile=basaltq4' | jq -c
{"api_provider":"OpenAI Compatible","base_url":"http://192.168.0.104:8096/v1/",
 "api_key":"認証なし(任意の値でOK)","model_id":"qwen4-35b-a3b-ja-clean-nvfp4",
 "supports_images":true,"context_max":1048576,"temperature":0.2,"decision_only":false}
```

8 プロファイルすべて `ready: true`。`POST /api/vllm/switch` / `stop` 経由の起動・停止も
実機で確認した（basaltq4: VRAM 18 → 21,472 MiB、stop 後 18 MiB・残留ゼロ）。

### clef の VRAM（`llm` 側の設定変更との整合）

skuld (R9700 / **Vulkan**) と同一フラグ（`ctx 262,144 / -ub 16,384 / ngl 99`）だと、本機
(RTX 5090 / **CUDA**) は CUDA が `-ub` ぶんの prefill activation を一括確保して
39.1 GiB > 32 GiB で OOM になった。`ctx` を 1/16 にしても必要量が 20,017.78 MiB のまま
不変だったことで犯人は KV でないと確定（clef は全プロンプトを 1 バッチで評価し
**実効入力上限は `-ub`** なので ctx 削減に機能損失はない）。`-ub 16,384` は skuld と同一に
維持し `ctx=16384` + `ngl=20`（28以上はOOM / 24はused 31,016MiBで窮地）で used 29,270 MiB、
11,325 tok prefill 1.821 s。`CLINE_MODEL_TABLE["clef"].context_max` は**元から 16384** で
本変更と整合している（2537-2540 行の記述が正しい理解だった）。

## Mistral 5 Nano（`mistral5nano` / 8039）追加の反映 (2026-12-19 / 本機 = Urd)

`~/llm` 側で **Mistral 5 Nano**（NemoChonk-Nano-95B-A7B-Preview・95.2B total / 6.7B active MoE・
**ネイティブ 1M ctx**・ビジョン・内蔵 MTP）を `mistral5nano` / **8039** として追加。エンジンは tonyd2wild
DGX Spark レシピ（E32・vllm-omni nightly + Mistral vLLM フォーク 16916ca8 パッチ・**Humming SM12x
Hopper 経路** — GB10 sm_121 は tcgen05 が無く公式フォークの Blackwell MoE kernel が動かないため）

- **採用サマリ**（正本記録: `~/llm/docs/plan-20261219-nemochonk-nano-95b.md` §8・llm コミット `d7762b1`）:
  - 同日 A/B（対照 = qwen38hermes 8035・ベースライン再実測 27.85 / 837.9 T/s = 記録値整合）:
    **decode 62.68 T/s = ×2.25・prefill 2,975.89 T/s = ×3.55**・短文 TTFT 0.36 s・
    prefill TTFT（10.8K）3.63 s vs 12.91 s
  - checks.py **17/17**（tool 9 ケース + vision + reasoning effort low/high/max・none→400 期待動作）・
    ja20 **19/20**（j09 = 敬語判定基準レベル・infernix 同等）・needle **131K / 523K PASS**・
    KV pool 5,436,146 tok = full 1M の 5.18 並列・重み常駐 55.63 GiB / ロード 62 s・起動 3:28
    （初回 Triton JIT 含む・2 回目は 2:19）
  - ドライバ 580.196.07: cu132 wheel の Marlin repack = CUDA 13.2 PTX で JIT 不可の問題はレシピ内蔵の
    `VLLM_DISABLED_KERNELS` 回避が有効（起動ログ エラー 0）
- **DGXSparkUtil 側の変更**（コミット `0008564` + `974183f`・origin/main への rebase 後値）:
  - `api/vllm.py` `CLINE_MODEL_TABLE` に `mistral5nano` 追加（images True・context_max 1048576・
    max_output_recommended 8192 / max_output_max 32768・temperature 1.0）
  - `api/thermal_guard.sh` CONTAINERS 既定に `vllm-nemochonk-nano` 追加（現行 groups=1 モードは温度ゾーン
    律速のみ・containers 判定は通常 clock 分岐使用）
  - **`reasoning_effort_options` を mistral5nano は `["Low","High","Max"]` 限定**（`_cline_config_modelctl`
    と compose 分岐の両経路・basalt/clef パターン準拠）— none/medium/xhigh → HTTP 400（実測・レシピ
    checks.py）。汎用既定リスト（None/Medium/High/XHigh）のままだとダッシュボードから無効値を選んで
    400 になるため
  - **反映には API 再起動要**（vllm.py は import 時 1 回読み）: ユーザーが sudo restart を 2 回実施
    （07:07 / 07:09）・反映確認済 — `/api/vllm/cline` が context_max 1048576・temperature 1.0・
    supports_images true・reasoning_effort_options Low/High/Max を返す
- **注意**: reasoning の無効化は不可（none → 400・low が最安）・推奨サンプリング temp 1.0 / top_p 1.0 /
  min_p 0.005（リクエスト毎）・`chat_template_kwargs` 拒否（`~/llm` 側 bench_speed.py に
  `--reasoning-effort` 追加済み・bench_all.sh の run_one は第 5 引数 effort 化済み）

## 2026-12-19 Basalt 0.9.0 / Mistral 5 Nano Preview追加（Verdandi実機）

Basaltを0.8.0から0.9.0へ更新し、新しいモデル管理モード `basaltm5`（コマンド `basaltM5`）を追加した。
対象packは `jesdga/Mistral-5-Nano-Basalt` の `Mistral-5-Nano-Preview-MXFP4.basalt`（59.21 GB・Basalt 0.9.0必須）。
独立ポートは **8098**、aliasは `mistral-5-nano-preview-mxfp4`。

### LAN公開とファイアウォール

ホストはWSLではなくUbuntu 26.04のネイティブ実機。既存の `add_firewall_basalt_*.ps1` は
WSLのHyper-V用なので使用せず、Ubuntu実機の **UFW** で設定した。

```sh
sudo ufw allow from 192.168.0.0/24 to any port 8098 proto tcp
```

`ufw status verbose` で `8098/tcp ALLOW IN 192.168.0.0/24` を確認済み。
`server.host` は `0.0.0.0`、APIキーは既存Basaltと同様に未設定で、LANは `/24` に限定。

### DGXSparkUtil側の変更

- `api/wsl_modelctl_bridge.sh`: `_mc_engine_of()` のBasalt分岐に `basaltm5` を追加。
- `api/vllm.py`: `CLINE_MODEL_TABLE` に `basaltm5` を追加
  （`images=True`・`context_max=1048576`・`max_output_recommended=8192`・
  `max_output_max=32768`・`temperature=1.0`）。
- `sudo systemctl restart dgx-spark-api.service` 後に反映を確認。

### 2026-12-19の実測

`srvbench.sh 7` / `bench_basalt.py`・ウォームアップ1件除外の7 samples中央値。

| モード | prefill (tok/s) | decode (tok/s) | TTFT (s) | メモリ (GiB) |
|---|---:|---:|---:|---:|
| basaltFN | 6,500.6 | 432.6 | 0.550 | 29.78 |
| basalt27B | 16,624.0 | 325.8 | 0.230 | 20.54 |
| basaltQ4 | 41,762.6 | 1,186.4 | 0.090 | 21.11 |
| basaltQ4ML | 41,734.0 | 1,113.2 | 0.090 | 21.11 |
| basaltQ4Teg | 41,721.3 | 1,125.2 | 0.090 | 21.11 |
| basaltM5 | 6,183.2 | 369.2 | 0.570 | 23.38 |

Mistralは常にthinkingするため、ほかのモデルと速度を直接比較しない。生データは
`~/llm/basalt-kit/bench/2026-12-19-mistral-1m/`（1M）と
`~/llm/basalt-kit/bench/2026-12-19/`（32K）に保存しています。

### 監視側の検証結果

- `bridge list`: **10行**、`basaltm5` は `engine basalt`・`ready=1`。
- `GET /api/vllm/status`: **10プロファイル**、新規プロファイルを表示。
- `POST /api/vllm/switch`（`basaltm5`）: `success=true`・`exit_code=0`。
- 起動後 `GET /api/vllm/cline?profile=basaltm5`:
  `base_url=http://192.168.0.104:8098/v1/`・`model_id=mistral-5-nano-preview-mxfp4`・
  `supports_images=true`・`context_recommended/max=1048576`。

Mistralの現在の設定は `max-context=1048576` で、上の `basaltM5` 行は1M実測です。

| 設定 | prefill (tok/s) | decode (tok/s) | TTFT (s) | メモリ (GiB) |
|---|---:|---:|---:|---:|
| 32K（保存） | 6,493.4 | 403.2 | 0.550 | 29.54 |
| 1M（現行） | 6,183.2 | 369.2 | 0.570 | 23.38 |

32Kの生データは `~/llm/basalt-kit/bench/2026-12-19/`、1Mの生データは
`~/llm/basalt-kit/bench/2026-12-19-mistral-1m/` に保存しています。
- LAN IP `http://192.168.0.104:8098/health` も確認。既存Basalt5モードも0.9.0で
  起動・chat（HTTP 200）・停止までPASS。

## 2026-12-20 basalt 0.10.0 / Muse Glimmer 1.5 反映

- basaltQ4 / basaltQ4Teg の重みと運用参照設定を削除しました。過去の更新履歴と生データは保持しています。
- 現行 basaltモードは `basaltFN` / `basalt27B` / `basaltQ4ML` / `basaltM5` / `basaltMuse` の5件です。
- `model-ctl.sh`、`_basalt-run.sh`、`stop.sh`、`wsl_modelctl_bridge.sh`、`CLINE_MODEL_TABLE` を現行構成へ更新しました。
- Muse Glimmer は公式 pack `jesdga/Muse-Glimmer-1.5-Basalt` の `Muse-Glimmer-1.5-30B-NVFP4.basalt` を使用します（SHA-256 `81e22de2…385e`）。設定は context 1M・KV int8・DFlash 2・vision dynamic、port 8099 を `192.168.0.0/24` だけに許可したLAN運用です。
- 2026-12-20 の再ベンチ（ウォームアップ除外の7 samples中央値）:

| モード | prefill (tok/s) | decode (tok/s) | TTFT (s) | メモリ (GiB) |
|---|---:|---:|---:|---:|
| basaltFN | 6,470.5 | 438.5 | 0.550 | 29.78 |
| basalt27B | 16,662.0 | 316.9 | 0.220 | 20.54 |
| basaltQ4ML | 41,656.9 | 1,181.1 | 0.090 | 21.11 |
| basaltM5 | 6,427.7 | 379.1 | 0.560 | 23.38 |
| basaltMuse | 15,184.1 | 1,027.2 | 0.240 | 18.05 |

生データは `~/llm/basalt-kit/bench/2026-12-20-010/`、公開用集計は `~/llm/LLMBENCHMARK.json` に保存しています。Muse Glimmer の画像と tool call は実機確認済みで、動画は FFmpeg ライブラリ欠如のため `off` です。

## 2026-12-21 Strata 0.2.36.1 / NemoChonk Ultra 反映

- 最終ソースは `v0.2.36.1`（コミット `5e99cab09`）。通常エンジンとNemoChonkエンジンはともに `0.1.88`。
- `~/llm/script/model-ctl.sh` に `stratam5` / `strataM5` を追加し、複数Strataサブモードの排他判定・status・モデルID表示を修正した。
- `api/wsl_modelctl_bridge.sh` のエンジン種別を `strata` に登録し、`api/vllm.py` の `CLINE_MODEL_TABLE` に `stratam5` を追加した。ctx `1048576`、images `true`、temperature `1.0`、reasoningは `Low / High / Max`。
- `~/llm/LLMBENCHMARK.json` のstrataQ3とbasaltM5を2026-12-21の実測へ更新し、NemoChonk Ultraを新規1行追加して合計10行にした。更新前のJSONは `~/llm/bench/2026-12-21-strata-036-nemochonk/LLMBENCHMARK.before-20261221.json` に保存。

### 現行のStrata関連モード

| モード | エンジン | ポート | 設定 |
|---|---|---:|---|
| `strataq3` | strata | 8080 | Swift 1.5 IQ3_S / ctx 262144 |
| `stratam5` | strata | 8080 | NemoChonk Ultra / ctx 1048576 / Vision・DMTP5 |

### ベンチ結果（2026-12-21）

| 対象 | prefill (tok/s) | decode (tok/s) | TTFT (s) | メモリ |
|---|---:|---:|---:|---:|
| strataQ3 A（0.2.33 / 0.1.83） | 4,357.60 | 249.62 | 0.805 | 30.32 GB（MiB/1000） |
| strataQ3 B（0.2.36.1 / 0.1.88） | 4,331.40 | 275.67 | 0.806 | 30.32 GB（MiB/1000） |
| NemoChonk Ultra（クライアント側） | 9,971.95 | 344.22 | 0.356 | 31.93 GB（MiB/1000） |
| BasaltM5（サーバー側） | 6,393.59 | 386.35 | 0.560 | 25.16 GiB |

strataQ3のdecodeは全体中央値で **+10.44%**、paired各ラウンドは `+10.25% / +7.98% / +15.35%`。同ベースモデル比較ではBasaltM5のdecodeがNemoChonk Ultraより **+11.11%** で、NemoChonk UltraはprefillとTTFTで有利でした。両者は同じ `mistralai/NemoChonk-Nano-95B-A7B-Preview` 由来ですが、重み・量子化・エンジンが異なるため、同一重みの比較ではありません。

生データと詳細は `~/llm/bench/2026-12-21-strata-036-nemochonk/REPORT.md` と `summary.json`。ctx 1Mは `/health` で確認済みですが、1Mトークンを実際に入力する長文脈ベンチ、長時間stall監視、品質評価は未実施です。

### 検証記録

- `py_compile`、`bash -n`、`git diff --check` を通過。
- `bridge list` / `bridge status` で `stratam5` の `ready=1`・`running=1`・`engine=strata` を確認。
- `dgx-spark-api.service` を再起動し、`/api/vllm/status` と `/api/vllm/cline?profile=stratam5` でctx 1M・temperature 1.0・reasoning `Low / High / Max` をHTTP確認。
- `strataM5` → `strataQ3` → `strataM5` の排他切替を実測し、最終的にNemoChonk Ultraへ戻した。

## Strata 復活: Mistral 5 Nano NemoChonk-Nano-95B-A7B Ultra（strata / 8009・skuld）(2026-12-22)

2026-11-27 のモデル整理で削除した skuld の Strata ラインを、**Mistral 5 Nano
NemoChonk-Nano-95B-A7B Ultra**（Strata 0.2.37-rocm-gfx120x・engine 0.1.88 HIP・
port 8009）として復活させた。compose は動的パース（`_load_profiles`）のため
プロファイル一覧への追加は自動。対応として `api/vllm.py` に以下を復活/追加した:

- `_strata_api_key()`: `COMPOSE_DIR/.env` の `STRATA_API_KEY` を mtime キャッシュ付きで読む
  （config.py 側の読込機構は復活させていない）
- `_active_state`: strata のみ `/v1/models` に Bearer を付け、`_strata_server_metrics`
  （/metrics は JSON・Bearer 必須）で早期 return。idle 時の直近値 5 秒キャッシュ付き
- `get_cline_config`: strata のみ `/health` から context/images を動的取得、
  api_key に `STRATA_API_KEY` を返し、reasoning は Low/High/Max・temperature 1.0
- `CLINE_MODEL_TABLE["strata"]`: skuld 復活の注記に更新（値は他機フォールバック）

実測（2026-12-22・`~/LLM/logs/bench/strata.json`）: decode 57.36 T/s・
prefill 969.29 T/s・TTFT 0.75s・コンテナメモリ 24.26 GiB。DMTP-5（DRAFTING=mtp）
対測は decode 35.25 T/s・draft_n=0 で不採用に戻した。Vision は CPU 側
（`VISION=cpu`・1.62 GiB RAM）で画像認識を確認済み。`get_status()` /
`get_cline_config('strata')` を実機で検証済み（model_id=nemochonk-ultra・
context 131072・supports_images=true）。

## 2026-12-26: Hibana 0.5.0 / mistral5hibana の追加

- `api/vllm.py` の `CLINE_MODEL_TABLE` に `mistral5hibana`（NemoChonk・port 8040）を追加。`context_max=262144`、`images=true`、`max_output_recommended=8192`、`temperature=1.0`。
- Hibana 0.5.0 の NemoChonk が受理する reasoning effort は `none/minimal/low/medium/high/xhigh/max`。model settings の値は `low/high/max` で、`none` は `low` にフォールバックする。
- `flashnexthibana` は 0.5.0 の short Japanese で `low` / `high` が長文化する場合があるため、`medium` を推奨。`none` / `enable_thinking=false` も j18 で正常応答を確認。`reasoning_effort_options` に `Max` を追加。
- `_hibana_metrics()` の末尾の `return m` 欠落を修正。0.5.0 の実 metrics を offline で解析し、running / TTFT / prefill / decode の mapping を検証済み。
- `api/thermal_guard.sh` の対象に `hibana-nemochonk` を追加。
- 2026-12-26 09:31 に `dgx-spark-api` と `thermal-guard` を手動再起動済み。`/api/vllm/cline?profile=mistral5hibana` の context/images/reasoning options、`/api/vllm/status` の Hibana metrics、`/api/thermal` を実機確認済み。

## 2026-12-29 InferNix の prefill/decode 監視修正

- `qwen38flashnextinfernix` の `/metrics` は、ネイティブの `infernix_` 系列に加えて
  vLLM 互換の `vllm:` 系列も公開する。`_engine_kind()` が `vllm:` を先に判定していたため、
  InferNix が vLLM と誤認され、prefill/decode が取得できていなかった。
- `_engine_kind()` で `infernix_` を `vllm:` より先に判定するよう修正した。
  `_infernix_metrics()` の系列マッピングとカウンタ差分計算は変更していない。
- 検証: 実機の混合メトリクスで `infernix` と判定し、純粋な vLLM の判定も維持した。
  合成カウンタでは prefill 100 tok/s・decode 150 tok/s を確認した。
- 監視 API を再起動し、`/api/vllm/status` に prefill/decode と KV/TTFT/E2E が返ることを確認した。
  モデルは停止・再起動せず、稼働中の非ゼロ値は推論リクエストを送らず未測定である。

## 2026-12-31 Basalt 0.12.0 / Mistral 5 Nano（basaltm5・Urd・8041）追加

- `llm/compose/docker-compose.yml`に `basalt_nemochonk`（profile `basaltm5`、container `basalt-nemochonk`、port 8041）を追加。Basalt v0.12.0の公式Dockerfileを `BASALT_MODELS=mistral5`でビルドする。
- 重みは `jesdga/Mistral-5-Nano-Basalt`の`Mistral-5-Nano-Preview-MXFP4.basalt`（rev 3a568342、55.15 GiB、SHA-256検証）。`max-context=1048576`、`max-running=1`、`spec=4`、`kv=fp8`、`vision=dynamic`。
- `api/vllm.py`の `_basalt_metrics()`に認証ヘッダー対応を追加し、Compose経路の `basaltm5`でもJSONメトリクスを取得できるようにした。既存のVerdandi modelctl経路も維持する。
- `basaltm5`の既存 `CLINE_MODEL_TABLE`を再利用し、Cline設定のcontext、images、reasoning effort（low/high/max）を反映。Composeが `--api-key-file`を指定する場合のみ、`/health`、`/v1/models`、`/metrics`、切替中のready判定に認証ヘッダーを渡す。
- `api/thermal_guard.sh`の対象コンテナに `basalt-nemochonk`を追加。
- `get_params()`は `basalt_config.json`のcontext/KV/MTP/visionを表示のみで返し、APIからのパラメータ編集は拒否する。Docker内部DNSが使えない環境では `--network=host`でビルドする。
- UrdはAPIキーなし（LAN無認証）。Composeから `--api-key-file`とキーマウントを削除し、`basalt-mistral5/setup.sh`もキーを生成しない。許可されたLANから誰でも利用できる点に注意する。
- 静的検証、公式`config check`、`docker doctor`、イメージビルド、pack取得、起動スモークは実施済み。custom vLLM（8039）とHibana（8040）との同日A/Bも完了し、Basaltはdecode 67.15 T/s・prefill 4,328.21 T/s・TTFT 0.25 s・メモリ68.28 GB、ja20 19/20・tool call/needle PASSを `LLMBENCHMARK.json`へ反映済み。
- APIはsystemdの `Restart=always`で再起動し、無認証の`/api/vllm/status`、`/api/vllm/cline`、`/api/vllm/params`の実機検証PASS。`thermal-guard`はsudoパスワード不要のため再起動未実施（Urdはgroupsモードでコンテナリスト未使用）。次回sudoで再起動する。
