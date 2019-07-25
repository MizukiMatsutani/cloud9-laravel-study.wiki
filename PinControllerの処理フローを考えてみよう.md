```
<?php

namespace App\Http\Controllers\Api;

use Illuminate\Http\Request;
use App\Http\Controllers\Controller;

class PinController extends Controller
{
    /**
     * 現在地の場所にピンを打って、近く（１００M）の場所でピンを５分以内に打った人が友達になるメソッド
     */
    public function store(Request $request)
    {
        /**
         * input: 緯度、経度、自分の情報
         */
         // 自分のピンを打ちたい場所の（緯度と経度）をリクエストから取得
         
         // ピンを打つ
         //    -> Pinsテーブルの自分の情報をDeleteする
         //    -> PinsテーブルにInsertする
         
         // xxxxxx
         
         // まだ友達でない人を探す
         //    -> xxxxxxx
         
         /**
          * input: 自分の緯度経度、　自分以外(Pinsの自分以外、まだ友達でない、作成日時が５分以内）の緯度経度
          */
         
         // 友達になれそうな人を探す
         //    -> （自分の）リクエストの緯度経度と自分以外の緯度経度と比較して１００M以内の人のID
         
         // 友達になる
         
         // 友達になったら、友達になった人の情報をレスポンスする
    }
}
```
