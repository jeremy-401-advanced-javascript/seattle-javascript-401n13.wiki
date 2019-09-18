A quick intro to React’s props.children

Link to material provided here: https://codeburst.io/a-quick-intro-to-reacts-props-children-cb3d2fce4891 

Helpful code snippet is provided below to help to get a base understanding of props.children

`//App.js
import React, { Component } from 'react';
import Picture from './Picture';
import Button from './Button';
class App extends Component {
  constructor(props) {
    super(props);
this.state = {
      pictures: [
        {id: 1, src: 'http://via.placeholder.com/200x100'},
        {id: 2, src: 'http://via.placeholder.com/400x200'},
        {id: 3, src: 'http://via.placeholder.com/200x100'}
      ],
      currentPic: null
    };
this.setCurrentPic = this.setCurrentPic.bind(this);
  }
setCurrentPic(id) {
    this.setState({currentPic: id});
  }
render () {
    return (
      <div>
        <div className='squares'>
          {this.state.pictures.map((picture) => {
            return (
              <Picture key={picture.id} src={picture.src}>
                <Button
                  pictureSrc={picture.src}
                  setCurrentPic={this.setCurrentPic}
                  id={picture.id}
                />
              </Picture>
            )
          })}
        </div>
        <div>
          <p>Current selected picture ID is {this.state.currentPic}</p>
        </div>
      </div>
    )
  }
}
export default App;
//Picture.js
import React, { Component } from 'react';
const Picture = (props) => {
  return (
    <div className='picture'>
      <img src={props.src} className='picture'/>
      {props.children}
    </div>
  )
}
export default Picture;
//Button.js
import React, { Component } from 'react';
class Button extends Component {
  constructor(props) {
    super(props);
    this.state = {
      pictureId: null,
      label: null
    };
    this.buttonLabel = this.buttonLabel.bind(this);
  }
buttonLabel(src) {
    src.includes('200x100')
    ? this.setState({pictureId: this.props.id, label: 'Small'})
    : this.setState({pictureId: this.props.id, label: 'Large'})
  }
componentDidMount() {
    this.buttonLabel(this.props.pictureSrc)
  }
render() {
    return (
      <div>
        <button
          onClick={() => this.props.setCurrentPic(this.props.id)}
        >
          {this.state.label}
        </button>
      </div>
    )
  }
}
export default Button;`