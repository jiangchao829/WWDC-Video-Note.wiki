# WWDC Introducing SwiftUI: Building Your First App
https://developer.apple.com/videos/play/wwdc2019/204/
2019 WWDC大会 apple推出一个新的UI框架---SwiftUI
## swiftUI Xcode 新特性
大会现场用Xcode演示swiftUI的demo 有两个比较明显的变化
1：swiftUI的代码风格和语法是完全独立的 和UIKit差距很多
2: xcode可以和Android Studio一样改动代码 右侧UI实时变化 ps：oc也可以通过一些手段来达到这个效果 但是还是不如这个优雅
## demo
struct RoomDetail : View {
     let room: Room
     var body: some View {
         Image(room.imageName)
         .resizable()
         .aspectRatio(contentMode: .fit)
}
这段代码就是最简单的一个swiftUI的代码 他的意思就是 一个界面里 有一个imageView 他的mode是fit
很明显的变化就是 没有像UIView的基类 各种.语法 类似于流行的adapter适配器模式的代码风格
## 属性定义
let room: Room
@State private var zoomed = false

以上两个是在swiftUI中定义属性的方式 （目前还不知@State是啥意思 估计咋其他的session中会解释吧）

## tableView展示

struct StreetRow: View {
    
    var name: String
    
    var body: some View {
        Text("The street name is \(name)")
    }
}

这就是创建了UITbableViewCell 

struct ListViewDemo: View {
    var body: some View {
        List{
            //当然可以有多种不同的Row哦
            StreetRow(name: "The Lodon Street")
            StreetRow(name: "The Joe's Street")
            StreetRow(name: "The House Street")
        }
    }
}

list 就等同于OC的tableView 这就是简单的tableView的展示了
## 组header和组footer

struct ListViewDemo: View {
    var body: some View {
        return List{
            Section(header:Text("some streets one"), footer: Text("Fotter1")){
                TaskRow()
                TaskRow()
                TaskRow()
            }
            Section(header:Text("some streets two"), footer: Text("Fotter2")){
                TaskRow()
                TaskRow()
                TaskRow()
            }
        }
    }
}

Section 相当于OC的组标题  里面的header和footer就是OC的组headr和footer
## 编辑模式

struct ListViewDemo: View {
    
    //数据数组
    @State private var streets = [Street(name: "The Lodon Street"), Street(name: "The Joe's Street"), Street(name: "The House Street")]
    
    var body: some View {
        
        func deleteRow(at offsets:IndexSet) {
            streets.remove(atOffsets:offsets)
        }
        
        return List{
            ForEach(streets, id: \.self) { street in
                StreetRow(street: street)
            }.onDelete(perform: deleteRow)
        }
    }
}

这就实现了 tableView的左滑删除
swiftUI左滑删除你会发现他只要删除cell就行了 你的数据源它会自动删除数据源的数据 因为swiftUI默认实现类似RX系列的双向绑定机制（牛逼）

## swiftUI默认实现了控件夜间模式 