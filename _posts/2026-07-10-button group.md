---
title: Button Group
categories: [Android, Jetpack Compose]
tags: [Android, Jetpack Compose, Material 3 Expressive]
---
[ボタングループ](https://m3.material.io/components/button-groups/overview)が分かりにくいです．

1⃣選択されたボタンの角が四角く，選択されていないボタンの角が丸いボタングループ，2⃣選択されたボタンの角が丸く，ボタングループの端の角が<ins>丸く</ins>，それ以外の角が四角いボタングループ（round connected button group）だけでなく，3⃣<ins>（たぶん）</ins>選択されたボタンの角が丸く，選択されていないボタンの角が<ins>四角い</ins>ボタングループ（square connected button group）もあるようです（[https://m3.material.io/components/button-groups/specs](https://m3.material.io/components/button-groups/specs)）．

<ins>standard button group</ins>：

選択されたボタンと隣接するボタンの幅が一時的に変化します（[https://m3.material.io/components/button-groups/specs](https://m3.material.io/components/button-groups/specs)，[https://m3.material.io/components/button-groups/guidelines](https://m3.material.io/components/button-groups/guidelines)）．その際，隣接するボタンのコンテンツが中心からずれています（[https://issuetracker.google.com/issues/552043096](https://issuetracker.google.com/issues/552043096)）．

OverflowIndicatorにより，画面の横幅を超えるボタンをメニューに入れることができます（[https://m3.material.io/components/button-groups/guidelines](https://m3.material.io/components/button-groups/guidelines)）．メニュー内のボタンが選択されているのが分からないです（[https://issuetracker.google.com/issues/585624838](https://issuetracker.google.com/issues/585624838)）．toggleableItemではなくcustomItemを使用することで，メニュー内のボタン（本当はメニューアイテム）に手動でアイコンを付けることができます（ToggleButtonだけではなくElevatedToggleButton，FilledTonalToggleButton，OutlinedToggleButtonを使用することもできます．ボタンにツールチップを付けることもできます）．でも，たくさん書かなくてはいけません．

1⃣選択されたボタンの角が四角く，選択されていないボタンの角が丸いボタングループです．

```kotlin
val themes = listOf(
    "0",
    "1",
    "2"
)
var selectedIndex by rememberSaveable {
    mutableIntStateOf(
        0
    )
}
ButtonGroup(
    {
        ButtonGroupDefaults.OverflowIndicator(
            it
        )
    }
) {
    themes.forEachIndexed { index, theme ->
        toggleableItem(
            selectedIndex == index,
            theme,
            {
                selectedIndex = index
            }
        )
    }
}
```

<ins>connected button group</ins>：

ボタングループをページの幅いっぱいに広げます（[https://m3.material.io/components/button-groups/guidelines](https://m3.material.io/components/button-groups/guidelines)）．ボタンにツールチップを付けることもできます．Googleドライブのボタングループはページの幅いっぱいではなく，ボタングループ内のボタンはToggleButtonではなくFilledTonalToggleButtonです．

RowではなくFlowRowを使用することにより，画面の横幅を超えるボタンを次の行に配置することができます（[https://developer.android.com/develop/ui/compose/layouts/flow?hl=ja](https://developer.android.com/develop/ui/compose/layouts/flow?hl=ja)，[https://github.com/material-components/material-components-android/blob/master/docs/components/ButtonGroup.md#overflow-mode---wrap](https://github.com/material-components/material-components-android/blob/master/docs/components/ButtonGroup.md#overflow-mode---wrap)）．

shapesを設定しないと1⃣選択されたボタンの角が四角く，選択されていないボタンの角が丸いボタングループになります（想定外の使い方でしょうか？）．shapesを設定すると2⃣選択されたボタンの角が丸く，ボタングループの端の角が丸く，それ以外の角が四角いボタングループ（round connected button group），3⃣選択されたボタンの角が丸く，選択されていないボタンの角が四角いボタングループ（square connected button group）になります．

```kotlin
Row(
    Modifier.fillMaxWidth(),
    Arrangement.spacedBy(
        ButtonGroupDefaults.ConnectedSpaceBetween
    )
) {
    val themes = listOf(
        "0",
        "1",
        "2"
    )
    var selectedIndex by rememberSaveable {
        mutableIntStateOf(
            0
        )
    }
    themes.forEachIndexed { index, theme ->
        ToggleButton(
            selectedIndex == index,
            {
                selectedIndex = index
            },
            Modifier.weight(
                1f
            ),
            shapes = when (index) {
                0 -> ButtonGroupDefaults.connectedLeadingButtonShapes()
                themes.lastIndex -> ButtonGroupDefaults.connectedTrailingButtonShapes()
                else -> ButtonGroupDefaults.connectedMiddleButtonShapes()
            }//2⃣
//            shapes = ButtonGroupDefaults.connectedMiddleButtonShapes()//3⃣
        ) {
            Text(
                theme
            )
        }
    }
}
```

[https://github.com/manabu-nakamura/appc/blob/main/counter/src/main/java/com/github/manabu_nakamura/counter/MainActivity.kt](https://github.com/manabu-nakamura/appc/blob/main/counter/src/main/java/com/github/manabu_nakamura/counter/MainActivity.kt)

テーマの選択にはconnected button groupがすすめられているようですが，standard button groupと比べ，選択されていないボタンが分かりにくいです（[https://m3.material.io/components/button-groups/guidelines](https://m3.material.io/components/button-groups/guidelines)）．ボタンの間のすき間が狭いからでしょうか？　ToggleButtonではなくElevatedToggleButton，FilledTonalToggleButton，OutlinedToggleButtonを使用することにより，選択されていないボタンが分かりやすくなります（ElevatedToggleButtonはいまいちです）．

TooltipBoxは大きさがない（Modifier.animateWidth()，Modifier.weight()が効かない）です．TooltipBoxをBox（か何か）で囲い，Box（か何か）をModifier.animateWidth()，Modifier.weight()にし，TooltipBoxの中身をModifier.fillMaxWidth()にすればいいです．Box（か何か）をTooltipBoxで囲んでも意味がありません．

[https://m3.material.io/blog/building-with-m3-expressive](https://m3.material.io/blog/building-with-m3-expressive)の例が変です：square connected button groupの例で，選択されたボタンと隣接するボタンの幅が一時的に変化しています．