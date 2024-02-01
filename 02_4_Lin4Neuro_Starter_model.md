アミュレット社から[Lin4Neuro Starter model](https://www.amulet.co.jp/solutions/lin4neuro_starter/)が発売されています(2023年12月現在、税込み187000円、ディスプレイ、キーボード、マウス別)。アミュレット社の厚意で、ABiSチュートリアル用にセットアップが完了したものをご準備いただけます。上記のリンクから見積もりをとる際、「ご質問・ご要望等」に、「2024年1月〜3月のABiS MRI画像解析チュートリアルに使用する設定でお願いします」と記載してください。なお、納期は1週間かかりますので、注文される場合は、早めにご注文ください。

COI: 根本清貴は、Lin4Neuroを開発していますが、アミュレット社からは報酬を受けていません。アミュレット社は、Lin4Neuroの目指す精神に賛同してくださり、Lin4Neuroがプリインストールされたハードウェアを出荷してくださっています。

## Powerstep Tower for Lin4Neuro, Lin4Neuro Starter model をすでにご購入の方へのインストラクション

### 2月17日: FreeSurfer

- リポジトリのアップデートをお願いします。以下をコピペしてください。

    ```
    codename=$(lsb_release -c | cut -f 2)
    cd ~/git/lin4neuro-${codename}
    git pull
    ```


