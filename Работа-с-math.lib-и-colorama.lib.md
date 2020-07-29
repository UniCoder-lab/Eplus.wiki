## Так давайте напишем простенький FFT

### С начало мы инициализируем основные данные


![https://i.imgur.com/dK6dtK2.png](https://i.imgur.com/dK6dtK2.png)


### Теперь добавляем FFT Данные  ` FFT = E:soundFFT( "Music" ) `

### Мы сделали основную инициализацию данных, теперь сам код. Давайте сделаем чтоб голограммы строились кругом

`
if( holoAmount() < Settings[ "Count", number ] ){

    for( H = 1, Settings[ "Count", number ] + 1 ){

        holoCreate( H )

        holoPos( H, E:setVec( cos( H * 360 / Settings[ "Count", number ] ) * Settings[ "Dist", number ] , sin( H * 360 / Settings[ "Count", number ] ) * Settings[ "Dist", number ]  , 30 ) )  
 
        holoDisableShading( H, 1 ) holoShadow( H, 0 )

    }
}
`

### Теперь наши голограммы строится вокруг, Давайте сделаем действие, чтоб они кружились вокруг чипа, мы сделаем одну холку и запарентим к другим и будем нашу главную голограмму крутить, Давайте сделаем для красоты еще пару вещей например чтоб под бит музыки цвет меняло



`if( changed( holoAmount() == Settings[ "Count", number ] ) )``{`
    
    `Settings[ "Global", number ] = holoAmount() + 1`

    `holoCreate(  Settings[ "Global", number ], E:setVec( 0, 0, 80 ) ) holoAlpha( Settings[ "Global", number ], 0 )`

    `holoDelete( Settings[ "Global", number ] - 1 )`
    

    `for( Parent = 1, Settings[ "Count", number ] ){`
           `holoParent( Parent, Settings[ "Global", number ] )`
    `}`
`}`
  



### Так осталось сделать визуальные эффекты 



`holoAng(  Settings[ "Global", number ] , E:setAng( 0 , curtime() * 4, 0 ) )`


`for(FTT = 1, Settings[ "Count", number ] ){`
    `holoColor( FTT, rgb(15 , 1 , clamp( FFT[FTT, number] / ( Settings[ "Count", number ] / 2) , 0, 1) ) )`
`}`


### Наш проект готов


### На всякий случай весь код: 

`@name Music `

`@persist [ Settings Music ]:table `

`interval( 100 )`

`if( first() ){`

    `#include "lib/eplus"`
    `other( "math.lib" )`
    `other( "colorama.lib" )`
    
    `Settings[ "Dist", number ] = 100`
    `Settings[ "Count", number ] = 40`
    
    `Music = table(`
        `"Record" = "http://air.radiorecord.ru:8101/rr_320",`
        `"RecordVip" = "http://air.radiorecord.ru:8102/vip_320"`
    `)`
    
    `soundURLload( "Music", Music[ "RecordVip", string ], 1, 0, E )`

`}`

`FFT = E:soundFFT( "Music" )`


`if( holoAmount() < Settings[ "Count", number ] ){`

    `for( H = 1, Settings[ "Count", number ] + 1 ){`

        `holoCreate( H )`

        `holoPos( H, E:setVec( cos( H * 360 / Settings[ "Count", number ] ) * Settings[ "Dist", number ] , sin( H * 360 / Settings[ "Count", number ] ) * Settings[ "Dist", number ]  , 30 ) )   `

        `holoDisableShading( H, 1 ) holoShadow( H, 0 )`

        `znbHoloSolid( H )`
    `}`
`}`

`if( changed( holoAmount() == Settings[ "Count", number ] ) ){`
    
    `Settings[ "Global", number ] = holoAmount() + 1`

    `holoCreate(  Settings[ "Global", number ], E:setVec( 0, 0, 80 ) ) holoAlpha( Settings[ "Global", number ], 0 )`

    `holoDelete( Settings[ "Global", number ] - 1 )`
    
    `for( Parent = 1, Settings[ "Count", number ] ){`

           `holoParent( Parent, Settings[ "Global", number ] )`

    `}`
`}`

`holoAng(  Settings[ "Global", number ] , E:setAng( 0 , curtime() * 4, 0 ) )`


`for(FTT = 1, Settings[ "Count", number ] ){`

    `holoColor( FTT, rgb(15 , 1 , clamp( FFT[FTT, number] / ( Settings[ "Count", number ] / 2) , 0, 1) ) )`

`}`


