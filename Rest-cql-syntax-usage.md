= 前言

RestCQL 語法介紹，以下簡稱 CQL。

= 查詢服務可提供的資源

CQL 所定義的服務就是提供 Backend API的 host，在 Spring Cloud微服務架構下就是指跟 Service Register註冊的服務名稱。所謂資源，就是指以 Resource Based的 Restful 風格設計的 API所回傳的 Value Object，以 Java來說，資源名稱就是 class fullName，也可以寫 simpleName代替(沒重複的話)。資源也可能進一步藏在 Value Object裡，例如 ECC會包在 Response VO的 result屬性下，可以事先在 CQL Query的組態中加以定義。注意，如果是 RPC類的 API，CQL用起來可能會綁手綁腳。

可以下

    GET cql/resources/{service-name}    例如 cql/resources/order-service

得知 order-service這個服務提供的資源列表，知道資源名稱後，就可以進一步查詢該資源提供的 API操作跟結構資訊

    GET cql/resources/{service-name}/{resource-name}    例如 cql/resources/order-service/ProductOrder

若只想知道有哪些 API操作就下

    GET cql/resources/{service-name}/{resource-name}/mappings    例如 cql/resources/order-service/ProductOrder/mappings

使用 CQL時通常不需關心 API的呼叫格式是什麼，會比較想知道結構資訊，order-service範例如下

    GET cql/resources/{service-name}/{resource-name}/structure    例如 cql/resources/order-service/ProductOrder/structure

觀察到它只有一種資源結構，回傳

    {
      "memberNo": "string",
      "orderId": "number",
      "description": "string",
      "_class": "com.ezstore.order.model.ProductOrder",
      "items": [
        {
          "productId": "string",
          "count": "number",
          "_class": "com.ezstore.order.model.ProductItem"
        }
      ]
    }

結構型態都是用 JSON格式來呈現，但屬性值並不是真正屬性的值，代表的是屬性型態，以 JavaScript標準格式來呈現。例如 {"memberNo": "string"}，表示 orderId這個屬性存的是 string型態，{"count": "number"}，表示 count這個屬性存的是 number型態。第一層的 _class屬性 "com.ezstore.order.model.ProductOrder"，就是資源名稱，也可以用 ProductOrder這個 Simple Name來取代。有了不同資源的結構資訊，才可以進一步去組合出想要的複合式結構資源。

= Composite Resource Structure Description

CQL 會根據描述的複合式資源結構來推斷整體的組成構造，從根節點開始一層一層往下進行資源推斷，採用 Preorder Traversal，例如

    { 
        Order { 
            Product,
            Customer { 
                Credit 
            }
        }
    }

是先推論完根節點 Order後，接著才是 Product -> Customer -> Credit，或者 Customer -> Credit > Product，因 Customer跟 Product位在 Order下同一個階層，因此誰先誰後是不一定的。
當走到 Order這一節點時，會根據 Order是否有聲明未知的屬性需要被解析 (即 '?' 開頭的參考節點，請看下面介紹)，自動去推論能填補所需資訊的 Backend API，另外若是 Order有提供 _service或 _resource 的 directive屬性，也可以輔助 CQL進行推論 (請看下面介紹)。總之，描述的越少(例如只揭露 memberNo屬性，但 ProductOrder跟 Customer這兩筆資源都具有這個屬性)，就有可能推論出來的資源不是你真正你像要的，詳細的越詳細(例如揭露資源全部的結構)，推論會越精確，但也會失去一定的彈性
(例如 Backend API規格會變，資源結構也可能會變)。

CQL 本身具有 Cross References判斷機制，使得 Preorder Traversal走法會更聰明，例如

    {
        customer: {
            name: ?,
            memberNo: $.order.memberNo
        },
        order: {
            orderId": 1,
            memberNo: ?
        }
    }

因為發現 customer資源底下的 memberNo要參考到 order資源的 memberNo，因此會等到 order資源解析完畢後，才會再去解析 customer資源。否則，這兩筆資源誰先解析的順序是任意的。但如果 order資源也需要參考到 customer資源內容，就會造成 Cross References錯誤。

== 語法

採用 JSON語法去描述複合式資源結構，但不是非常嚴謹的 JSON，例如屬性名稱不一定要用 "" 括起來，但如果內含空白字元，還是只能用 "" 去描述。

== Reference

Reference 除少數 CQL自行定義外，大都採用 JsonPath語法，當 CQL走訪來到這一層節點時，會去嘗試解析 Reference應該代表的值。Reference只允許參考 string, number, array(內含 primitive) 和 boolean，不允許參考 object，主要考量是怕會造成 Circular Reference。但遞延參考 (Deferred References，請參考 <<composite-resource-structure-description_deferred-reference>>)則沒此限制，因為所 Reference 對象已經完全被解析完了。

|===
|Reference |Description

|$
|參考本身複合式資源結構的根節點

|?
|參考某一未知來自請求特定資源的根節點

|@
|相對本身複合式資源結構的目前節點

|*
|Wildcard. 通配節點

|[]
|Array型態的參考節點

|.<name>
|在這一層參考符合 name名稱的節點

|..<name>
|Deep Scan. 往下參考符合 name名稱的所有節點，回傳型態 Array

|...<name>
|持續往上層參考第一個符合 name名稱的節點

|.()
|參考的簡便寫法，'()' 會被替換成屬性名對應的 <name>

|${}
|{} 內夾帶要執行的 Script內容，裡面可以同時塞入多個 Reference，預設是用 JavaScript去解析並回傳

|#{<param>}
|Stroed CQL專屬的外部參考輸入，CQL執行前一開始就會被解析了
|===

== Reference Example

    {
        orderId: 1,
        memberNo: A0001,
        description: 小客戶的訂單,
        items: [{ 
                    productId: LV01, 
                    count: 3 
                  },
                  { 
                    productId: GUCCI02, 
                    count: 5 
                  }],
        customer: {
                      memberNo: A0001, 
                      name: "Leslie Lain",                 // 字串內容中間有空白字元
                      gender: true,
                      birthday: 1988/5/5, 
                      address: 桃園中壢, 
                      phoneNumber: "0911222333"            // 加雙引號強調是字串 
                    }
    }

|===
|Reference Path |Resolved Value

|$.customer.name
|"Leslie Lain"

|$.items[0].productId
|LV01

|$..productId
|[LV01, GUCCI02]

|@.address (假設位於 $.customer這一 Level)
|桃園中壢

|@...description (假設位於 $.customer這一 Level)
|小客戶的訂單

|$.items[@].productId (假設位於 $.items[1]這一 Level)
|GUCCI02

|$.items[*].productId
|["LV01", "GUCCI02"]

|$.customer
| JsonPath會出現
                   {
                      memberNo: A0001, 
                      name: "Leslie Lain", 
                      gender: true,
                      birthday: 1988/5/5, 
                      address: 桃園中壢, 
                      phoneNumber: 0911222333
                    }
，但 CQL不允許推論用的一般 object參考，遞延參考例外

|${ @.address + "的" + @...description } (假設位於 $.customer這一 Level)
|桃園中壢的小客戶的訂單
|===

== Directives

複合式資源結構也可以額外給予 directives屬性，但它其實不屬於資源本身結構的一部分，是用來協助 CQL進行資源推論或是揭露附加資訊的。


例如以下的 directives是協助 CQL推論，為保持一定彈性，除 "_full"外，其他能不用請儘量不使用

|===
|Directive |Description |Default

|_service
|指定要進行推論的服務名稱
|?

|_resource
|指定要進行推論的資源名稱
|?

|_method
|HTTP API呼叫用的方法
|GET/POST

|_pattern
|API呼叫用的 URL格式
|?

|_binding
|指定複合式資源跟欲查詢資源的屬性 binding方式
|StrictName

|_condition
|條件成立才會繼續往下解析
|true

|_filter
|條件成立才會保留這個資源
|true

|_full
|是否回填該資源全部的屬性值
|false
|===

此外也有一些 directives屬性是 CQL執行完後可能會回傳的

|===
|Directive |Description

|_error
|API 呼叫錯誤訊息

|_warn
|API 呼叫警告訊息
|===

還有一種類型的 directives是呈現輔助資訊，當有設定就會顯示相關資訊

|===
|Directive |Description

|_traces
|呈現 API呼叫歷程記錄，只有第一個出現的 _traces才有效

|_spentTime
|該複合式資源全部走訪完的時間
|===

其他

|===
|Directive |Description

|_stuffing
|CQL其實看不到這個，因為會在前處理時就進行展開了，進一步說明請看 <<stuffing>>

|_reference
|等同於 <<composite-resource-structure-description_reference>>章節所述，但可以做到進一步的修飾，進一步說明請看 <<reference>>
|===

=== _pattern Directive

因為 _pattern指示子用法隱含很多使用上的技巧，因此有必要單獨拿出來討論。_pattern是對應到某個服務 API endpoint的 URL，例如您想呼叫 scm服務的 /catalog/spec API，它有個參數是 latest，型態是 Boolean，表示是否要取得最新的 spec資訊，您可以這樣下 CQL

    {
      _service: scm,
      _pattern: /catalog/spec,
      latest: true
    }

也可以用 Query參數方式附加在後面一起放在 _pattern裡

    {
      _service: scm,
      _pattern: /catalog/spec?latest=true
    }

除了 Query參數，URL Path參數形式的 API也可以如法炮製，例如有個服務 ma的 API

    {
      _service": ma,
      _pattern": /metric/resource/{oid},
      oid: 25049501-8880-4d79-b244-3a09d4ff55c3
    }

可以改寫成這樣

    {
      _service: ma,
      _pattern: /metric/resource/25049501-8880-4d79-b244-3a09d4ff55c3
    }

或者跟 Query參數形式的 API一起混合使用。

值得注意的是，雖然 ma服務這支 URL Path參數形式的 API的 _pattern是 /metric/resource/{oid}，oid是後端服務定義的參數名，但下 CQL時可不用一定要遵循後端服務參數命名也給 oid，意即下面寫法也是可以的

    {
      _service": ma,
      _pattern": /metric/resource/{XXXX},
      XXXX: 25049501-8880-4d79-b244-3a09d4ff55c3
    }

我們用 XXXX替代 oid，但這用法只限 URL Path參數形式的 API，Query參數形式的 API請照規範使用，連大小寫都要完全符合。

== Array Functions

只要參考的節點是 Array型態，就具備 Array才有的 Functions，不管 Array裡面是否是 string, number, boolean等 primitive型態，object Array也具備這些 functions

|===
|Function |Description |Output

|empty()
|判斷 Array是否為空
|Boolean

|length()
| Array大小，但統計時會略過解析失敗的資源
|Integer
|===


== Deferred Reference

由於 CQL資源解析是走 Preorder Traversal的順序，所以只要順序不對，JsonPath 參考的節點值可能無法順利被引用，但 Deferred Reference例外，會遞延到參考的節點被解析後才會進行引用。作法很簡單，只要在你原本參照的 JsonPath後面加上 '()'，就自動變成 Deferred Reference，例如 $.someNode.name 改寫成 $.someNode.name()，那麼只要 $.someNode.name順利被解析，就會馬上進行引用，跟複合式資源結構本身的 Preorder走訪無關，但注意的是，也可能發生 Preorder走到這準備要推論資源時，因參考節點還沒被解析的關係，Deferred References也還沒開始引用，因此不能拿來做資源的推論參考。但它可以用來參考 object，一般的 Reference不行。

    {
        "orderId": 1,
        "customer":
        {
            "name": "?",
            "memberNo": "$.memberNo"
        },
        "items": 
        [{
            "productId": "?"
        }],
        "customerName": "$.customer.name()",      // 會遞延到 $.customer.name 的值完全被解析後才會進行參考
        "items_count": "$.items.length()"         // 會遞延到 $.items 這個 Array內容值完全被解析後才會進行參考，回傳 $.items Array大小
    }

Array Functions 本身也是 Deferred References後的 Function，會遞延到參考的 Array被解析後才會進行 Function運算


= 客製化符合 ECC UI規範的回傳結構

利用上述介紹的 Reference和 Function語法，我們可以客製化回傳結構，例如符合 ECC規範

    {
        success: $.._error.empty(),    // success可想成去判斷 API呼叫過程是否有 error，所以就去蒐集 _error這個 directive集合，並判斷集合是否為空
        msg: $.._error(),              // msg這邊是用來記錄所有 _error的訊息集合
        result: {                      // 真正回傳的複合式資源結構顯示在這
                    ....
                }
    }

= Script

有時候被 Reference的對象並不是要直接的內容，例如 $.customer.memberNo，假設 $.customer.memberNo的值是 "A0001"，Reference 被解析後就是 "A0001"。但也有可能需求是要修飾過後的值，例如 "A0001_Cust"，所以我們是希望解析成 $.customer.memberNo + "_Cust"。這算是比較簡單的案例，有時轉換的規則方式很多變，這時候就只能透過撰寫 Script方式達成。Script目前只能用 Java Script解析，且必須是 ECMA Script 5.1以下，尚不支援 ECMA Script 6以上語法。Script是寫在 ${ XXX } 大括號裡面，如果只是 Script只有單行，加不加 return都可以，例如

    ${ $.name }
    ${ return $.name }
    ${ return $.name; }

上面是單行範例，三種方式表達意思都相同，如果是多行寫法範例撰寫如下

    ${ 
        var upperCase = $.name.toUpperCase();
        return 'Big ' + upperCase; 
    }

由於 $.name經過 CQL解析後的結果是 String，自然可以用 JavaScript 的 String方法，例如 toUpperCase()。也可以將常用 Script內容寫成 JS Function置放在 cql/script目錄下，CQL 啟動時即會載入，置放於此的 script並不受字串只允許用單引號的限制。

一個完整的範例如下

    {
        "actions": [
           {
               "name": "hi"
           },
           {
               "name": "hi2",
               "userUUIDList": ["123", "456"]
           },
           {
               "name": "hi3"
           }
        ],
        "test" : "${        
               var elements = $.actions;
               for (var i = 0; i < elements.length; i++) { 
                   if (elements[i]['userUUIDList']) {
                       return elements[i]['userUUIDList']; 
                   }
               }
               return null;          
        }"
    }

回傳值如下

    {
        "actions": [
           {
               "name": "hi"
           },
           {
               "name": "hi2",
               "userUUIDList": ["123", "456"]
           },
           {
               "name": "hi3"
           }
        ],
        "test" : ["123", "456"]
    }

ECoreCloud 因為查 Spec版號這特殊需求非常頻繁的關係，已於 cql/script內放了兩種 Script Function，說明如下

|===
|Function |Description |Example

|String.between(fromStr, endStr)
|找出字串中介於 fromStr和 endStr的部分字串
|'HappyChineseNewYear2017'.between('Happy', '2017'), 結果會是 'ChineseNewYear'

|extractSpecVerRange(str)
|找出字串中隱含的 Spec版號資訊
|extractSpecVerRange('candidate__intranetGateway-cht__V1_0_30'), 結果會是 '[V1_0_0,V1_0_30]'
|===

== 撰寫 Script的限制

Script內不允許再定義 function，另一個限制是如果 Script內容必須宣告字串，請用單引號 '字串'，不要用雙引號 "字串"。

= Stored CQL

事先把 CQL儲存起來，可以幫您管理 API異動、資源結構異動等事宜。

不同於直接下 CQL的執行方式，Stored CQL 是先把寫好的 CQL儲存起來，爾後再透過某種方式取出後 (EX: Http Request)，再去執行。Stored CQL寫法跟一般 CQL並無二致，差別只在於 Stored CQL多了 #{<param>} 語法，例如

    {
      orderId: #{orderId},
      description: ?
    }

#{<param>} 參數可透過外部輸入替換，例如 HTTP Request Parameter，請參考 <<stored-cql-api使用>> 章節範例

= CQL Query API使用

於提供 CQL Query的服務下

    POST cql/query

即可。

Post Body 內容則運用前述的 CQL語法。
預設執行 CQL Query時都會即刻去執行，若想提升效能可啟用快取，回傳的就會是快取的結果而不是當下直接執行的結果，可以在呼叫時多帶一個 Query參數 cache-age，例如

    POST cql/query?cache-age=60000

單位是毫秒，上述例子告訴 CQL快取機制請保存結果一分鐘，意即一分鐘內的查詢都不會再跑一次 API呼叫歷程，會直接呈現上一次的查詢結果。那要怎麼確定快取真的有生效呢? 除了從瀏覽器的 Dev模式查看 API回應時間，也可以查看 CQL的回應結果帶的 _executeTime內容是否有變動。

目前快取比對方式採用的是來源完全比對，意思是即使兩筆 CQL描述解析出來的資源內容是完全一樣的，但仍不會被系統視為應當採用相同的快取 (後續會再精進)。

還有其他 Query參數可參照下表:

|===
|Parameter |Description |Default

|full
|回傳資源內容是否全部顯示，但可於 _full複寫
|false

|trace
|是否顯示 API呼叫歷程，通常用於除錯時
|false

|cache-age
|快取結果保留時間(毫秒)
|-1

|limit
|允許單一CQL執行過程中的 API呼叫次數
|1000
|===

例如可以下

    POST cql/query?full=true&trace=true

表示 CQL執行的結果需全部結果內容都要顯示，並且結果要附帶 API執行呼叫歷程。

= Stored CQL API使用

API使用 GET、PUT、DELETE、POST等四種 HTTP Method對應到特定端點的取得、更新、刪除、執行 Stored CQL的四種操作。

== 新增或更新 Stored CQL

    PUT cql/stored/{cqlName}
    // 取得編號 1的訂單
    {
      orderId: 1,
      description: ?
    }

cqlName可以取個好記的名字例如，testApi，也可以再加 '/' 字元以分層管理，例如

    PUT cql/stored/orders/history
    PUT cql/stored/orders/current

兩筆 cqlName分別為 order/lookup跟 order/ship，但我們從名字可以很清楚地分辨，第一筆 Stored CQL是做歷史訂單的查詢，第二筆 Stored CQL是做目前訂單的查詢。

建議還可以加上些註解，方便以後回想，註解就是碰到第一個單行只有 '{' 左大括號字元前的所有字串。第一次成功的話會回 201 Created，第二次以後就視為更新 Stored CQL，成功回傳 200 OK。

== 查詢 Stored CQL

GET cql/stored/{cqlName} 會顯示單一 Stored CQL內容，若該 Stored CQL未被創建就會回 204。

GET cql/stored 會顯示所有 Stored CQL列表，也可以只顯示部分的 Stored CQL列表，例如 GET cql/stored/orders/，就只會顯示 orders相關的 Stored CQL。

== 刪除 Stored CQL

DELETE cql/stored/{cqlName}，執行成功第一次會回傳 200，重覆下第二次則會回傳 204。

== 執行 Stored CQL

就跟直接下 POST cql/query是一樣的，只是 Request Body不用帶 CQL，是呼叫已經 Stored好的 CQL來執行，例如假設有一個 Stored CQL名為 'get-order'，內容如下

    // 取得特定編號的訂單
    {
      orderId: #{orderId},
      description: ?
    }

執行是就改下 POST cql/stored/get-order，POST Body則帶

    {
      orderId: 1
    }

即可，#{orderId} 參數會被替換成 1，表示要抓取編好為 1的訂單。

