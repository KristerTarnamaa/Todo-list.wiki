Welcome to the Todo-list wiki!

This is the how-to tutorial for creating your own To Do list using React.

# Alustamine

Alustame alguses react app-i tegemisega kasutades commandi

`create-react-app todo-list`

Juhul kui command ei lähe läbi, siis palun kasutage commandi

`npm install create-react-app -g` Mis installib globalilt ära "Create-react-app"-i

## React appi tööle saamine

React appi paned tööle kasutades cfommandi

`npm start` 
Commandi täitmisel avab see automaatselt default brauseri ja läheb localhost:3000 kus ta hostib app-i

## Todo List loomine
Alguses liigume src kausta ning seal olevas app.js failis kustutame terve <header> </header> ja selle vahelised osad

Peale seda tekitame Components kausta src kausta sisse, ning seal kaustas loome Todolist.js faili
Sinna kirjutame me 

    import React, { Component } from 'react'
    
    class TodoList extends Component{
        render() {
            return (
                <div className="todoListMain">
                    <div className="header">
                        <form>
                            <input placeholder="Task"/>
                            <button type="submit">Add Task</button>
                        </form>
    
                    </div>
                </div>
            )
        }
    
    }
    
    export default TodoList    

Liikudes tagasi app.js kus me kustutasime <header> osad, siis sinna kirjutame asemele hoopis

    import React, { Component } from 'react';
    import './App.css';
    import TodoList from './Components/TodoList'
    
    class App extends Component {
      render() {
        return (
          <div className="App">
            <TodoList/>
          </div>
        );
      }
    }
    
    export default App;
# Andmete sisestamine ja salvestamine

Hetkese seisuga ei saada me ei andmeid ega salvesta neid hilisemaks vaatamiseks ka, ning järgmiseks sammuks muudame TodoList.js failis <form> tagis olevat koodi

Lõpp tulemus näeks välja nagu:

    <form onSubmit={this.props.addItem}>
                        <input placeholder="Task"
                            ref={this.props.inputElement}
                            value={this.props.currentItem.text}
                            onChange={this.props.handleInput}
                        />
                        <button type="submit">Add Task</button>
                    </form>

Järgmiseks sammuks on avada App.js, kus me kirjutame constructori, ning paar funktsiooni mis salvestavad andmeid

Constructori lõpp tulemus näeks välja selline
    class App extends Component{
     constructor() {
        super()
    
        this.state = {
          items: [],
          currentItem: {text: '', key: ''}
        }
      }
    ....
Funktsioonideks on handleInput ning addItem, mis tulevad lõpuks välja nagu

      handleInput = e => {
        const itemText = e.target.value
        const currentItem = {text: itemText, key: Date.now()}
        this.setState({
          currentItem
        })
      }

      addItem = e => {
        e.preventDefault()

        const newItem = this.state.currentItem
        if (newItem.text !== ''){
          const items = [...this.state.items, newItem]
          this.setState({
            items: items,
            currentItem: {text: '', key: ''}
          }

          )
        }
      }

Präeguse olemasoleva koodiga aga, ei saada ikka form andmeid veel korralikult.
selle parandamiseks on vaja tegeleda render()-iga

    render() {
      return (
        <div className="App">
          <TodoList addItem={this.addItem}
          inputElement= {this.inputElement}
          handleInput = {this.handleInput}
          currentItem = {this.state.currentItem}
          />
        </div>
      );
    }

#Salvestatud asjade kuvamine
Leht on küll püsti, aga submititud itemid ei kuva veel.


Lisame app.js faili paar rida veel lisades faili algusesse uue impordi
    import TodoItems from './Components/TodoItems'
ning renderisse peale <TodoList> lõppu 
    <TodoItems entries={this.state.items} />

Loome Components kausta TodoItems.js faili.

TodoItems ise on väike class, ühe funktsiooniga, mis võtab salvestatud itemid ning renderdab välja
Lõpp seisundiga näeb välja todoItems.js nagu

    import React, { Component } from 'react'

    class TodoItems extends Component {

        createTasks = item => {
            return(
                <li key={item.key}>{item.text}</li>
            )
        }
        render(){
            const todoEntries = this.props.entries
            const listItems = todoEntries.map(this.createTasks)

            return <ul className="list">{listItems}</ul>
        }
    }

    export default TodoItems
#Ülesannete kustutamine
Präeguseks saab rahulikult taske lisada ja kuvada, aga vanadest taskidest ei saa lahti veel.
itemite deletemiseks esimene samm on muuta createTasks() funktsiooni TodoItems.js-is
tuleb lisada ainult väike osa juurde

milleks oleks    `onClick={ () => this.props.deleteItem(item.key)}`

lõpp tulemus näeb välja nagu allolev koodijupp
        createTasks = item => {
            return(
                <li key={item.key} onClick={ () => this.props.deleteItem(item.key)}>{item.text}</li>
            )
        }

See pole piisav aga veel kustutamiseks. App.js-is on nüüd vaja kirjutada deleteItem funktsioon

      deleteItem = key => {
        const filteredItems = this.state.items.filter( item => {
          return item.key !== key
        })

        this.setState({
          items: filteredItems
        })
      }

enne kui kustutada saab aga, on vaja muuta <TodoItems> app.js renderis
Peale {this.state.items} on vaja lisada paar sõna
  deleteItem = {this.deleteItem}

#Teeme ilusaks
Nüüdseks töötab kood täielikult, kuid ei näe just väga muljetavaldav.
Installime npm-iga bootstrapi, jquery ja popper.js
    npm install bootstrap
    npm install jquery popper.js

Midagi erilist siin enam pole
TodoList.js-is peale <form>-i kuid enne <input>-i alusta uus <div> millel className'ks paned "input-group. 
<div> lõpetad peale <input>-i lõppu, kuid enne <button> algust.

<button> lisa ka className, milleks tuleb "btn btn-success" ja tehtud

TodoItems.js failis on ka ainult klassinimesi panna

esimesse <li> tag-i on vaja lisada  

    className="list-group-item"

ning teise <ul> tag-i on vaja muuta klassi nimi

     className="list-group"

Isiklikult eelistaksin kui oleks natukene väiksem terve app ekraanil, kuid see on ainult natukene css-i
Endal panin lihtsalt väiksed 25% marginsid nii vasakule kui paremale.



    .todoListMain {
      margin: 0% 25% 0% 25%;
    }
    .list-group{
      margin: 0% 25% 0% 25%;
    }