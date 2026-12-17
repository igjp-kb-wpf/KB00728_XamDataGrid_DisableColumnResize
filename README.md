# XamDataGrid 列幅の変更（リサイズ）を禁止する

XamDataGrid で、列幅の変更 (リサイズ) を禁止するサンプルです。
`FieldSettings` の `AllowResize` プロパティに `False` を指定すると、すべての列でリサイズができなくなります。列ごとに制御したい場合は、`Field` の `AllowResize` を指定します (サンプルではコメントで記載しています)。

詳しい解説は、KB 記事「[XamDataGrid 列幅の変更（リサイズ）を禁止する](https://kb.jp.infragistics.com/?p=728)」を参照してください。

## ポイント

- [MainWindow.xaml](XamDataGrid_Disable_Resize_Fields_CS/MainWindow.xaml): `XamDataGrid.FieldSettings` で `AllowResize="False"` を設定し、`FieldLayout` で `Id`、`Name`、`RegisteredDate` の 3 つの `Field` を宣言しています。
- [MainWindow.xaml.cs](XamDataGrid_Disable_Resize_Fields_CS/MainWindow.xaml.cs): `Item` クラスの定義と、`DataContext` に設定するダミーデータの生成を行っています。

## 実行方法

Visual Studio でソリューション `XamDataGrid_Disable_Resize_Fields_CS.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 22.2 のアセンブリ (`InfragisticsWPF4.DataPresenter.v22.2` など) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
