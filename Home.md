
`class SkiDaysCounter extends Component{`

`getPercent = decimal => {`
    `return decimal * 100 + '%'`
`}`
`calGoalProcess = (total,goal) => {`
    `return this.getPercent(total/goal)`
`}`

    `render(){`
        `const {total,power,backCountry,goal} = this.props;`
        `return(`
        `<section>`
            `<div>  <p>Total Days : {total}</p> </div>`
            `<div>  <p>Powder : {power}</p> </div>`
            `<div>  <p>BackCountry : {backCountry}</p> </div>`
            `<div>  <p>Goal : {this.calGoalProcess(total,goal)}</p></div>`
        `</section>`
        `)`
   `}`
        
    
`}`



`render(<SkiDaysCounter total={skiData.total} power={skiData.power} backCountry={skiData.backCountry} goal={skiData.goal}/>, document.getElementById('root'));`
