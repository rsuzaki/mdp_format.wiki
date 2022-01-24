MDPフォーマットは、2006年にリリースをした、mdiapp (現在はmdiapp+) で使用されている、標準画像フォーマットです。

https://nattou.org/

当初は、
* キャンバスやレイヤー情報をXMLで記録するMDIファイル (*.mdi)
* レイヤーのバイナリデータを保存するMDIBINファイル (*.mdibin)

の２つで１セットの画像ファイルだったんですが、扱いが面倒だったので、Packするという形で、MDPファイルにまとめました。
というわけで、現在のMDPファイルは、
* MDP Header (8 bytes)
* MDI Part (XML format)
* MDIBIN Part (Binary)

の3パートで構成されています。MDP Headerは、

~~~
#define MDIPACK_VER 0
#define MDIPACK_HEADER "mdipack"

  struct TMDIPack
  {
    char header[8]; // "mdipack "
    DWORD version;  // 0

    DWORD mdiSize;
    DWORD mdibinSize;
  };
~~~

という感じで宣言されています。DWORD は 4 byte ですね。

この後、XMLパートが mdiSize 分だけ続き、その後に mdibinSize だけバイナリパートが続きます。