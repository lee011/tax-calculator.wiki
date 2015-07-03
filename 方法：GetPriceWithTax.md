計算指定之銀碼之含稅價格與相應稅金。

命名空間：[[WindowsApplication44|命名空間：WindowsApplication44]]   
組件：WindowsApplication44 (在 WindowsApplication44.exe 中)

## 語法

    '宣告
    Public Function GetPriceWithTax( _
        inputNumber As Long, _
        taxRate As Double, _
        ByRef taxValue As Long _
    ) As Long

### 參數

* *inputNumber*

    型別：System.Int64    
    要轉換的數值。

* *taxRate*

    型別：System.Double   
    要用以計算的稅率。

* *taxValue*

    型別：System.Int64%   
    用以傳回包含計算出之稅金之參數。

### 傳回值

型別：System.Int64    
計算出之含稅價格。

## 備註

計算出的價格將從方法傳回值傳回，而稅金將從 taxValue 參數傳回。

## 請參閱

[[方法：GetPriceWithoutTax]]