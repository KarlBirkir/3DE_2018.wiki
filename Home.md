Plís skrifa svona:


`void fall(void)`
`{                // slaufusvigi opnast her fyrir foll`
    `if(true){    // en her fyrir flaedi`
        `geraShit();`
    `}`
`}`

En ekki:


`if(true)`
`{       `

`}`

Commenta mátulega, t.d.


`// leggur saman heiltolur a og b`
`int fall(int a, int b)`
`{`
    `return (a+b);`
`}`


En ekki otharflega eins og :


`int fall(int a, int b)`
`{`
    `if(a < 0){      // ef a er staerra en null`
    `return b-a;     // skila nidurstodu`
    `}`
`}`
