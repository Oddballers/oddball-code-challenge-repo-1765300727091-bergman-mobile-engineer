# oddball-code-challenge-repo-1765300727091-bergman-mobile-engineer

# Coding Challenge

## Problem Description
Hello Josh, this coding challenge is designed for the Mobile Engineer position you are applying for. This task is appropriate for a junior level candidate and will assess your skills in React Native and testing frameworks.

## Requirements
- Create a simple mobile application using React Native that displays a list of items retrieved from a mock API.
- Implement a feature that allows users to add a new item to the list.
- Write unit tests for the components using Jest.
- Write end-to-end tests using Detox for the main functionality.

## Technical Specifications  
- Use React Native version 0.64 or later.
- Ensure the application is responsive and works on both iOS and Android.
- Use functional components and hooks where applicable.
- Follow best practices for code structure and organization.

## Starter Files

### File 1: App.js
```javascript
import React, { useState, useEffect } from 'react';
import { View, Text, Button, FlatList, TextInput } from 'react-native';

const App = () => {
  const [items, setItems] = useState([]);
  const [textInput, setTextInput] = useState('');

  useEffect(() => {
    fetchItems();
  }, []);

  const fetchItems = () => {
    fetch('https://mockapi.io/items')
      .then(response => response.json())
      .then(data => setItems(data))
      .catch(error => console.error('Error fetching items:', error));
  };

  const addItem = () => {
    const newItem = { id: items.length + 1, name: textInput };
    setItems([...items, newItem]);
    setTextInput('');
  };

  return (
    <View>
      <TextInput 
        value={textInput}
        onChangeText={setTextInput}
        placeholder="Add a new item"
      />
      <Button title="Add Item" onPress={addItem} />
      <FlatList 
        data={items}
        renderItem={({ item }) => <Text>{item.name}</Text>}
        keyExtractor={item => item.id.toString()}
      />
    </View>
  );
};

export default App;
```

### File 2: App.test.js  
```javascript
import React from 'react';
import { render, fireEvent } from '@testing-library/react-native';
import App from './App';

test('renders add item input', () => {
  const { getByPlaceholderText } = render(<App />);
  const input = getByPlaceholderText('Add a new item');
  expect(input).toBeTruthy();
});

test('adds new item', () => {
  const { getByPlaceholderText, getByText } = render(<App />);
  const input = getByPlaceholderText('Add a new item');
  
  fireEvent.changeText(input, 'New Item');
  
  const addButton = getByText('Add Item');
  fireEvent.press(addButton);
  
  expect(getByText('New Item')).toBeTruthy();
});
```

### File 3: e2e/App.e2e.js  
```javascript
describe('App', () => {
  it('should add a new item', async () => {
    await device.launchApp();
    
    await element(by.placeholder('Add a new item')).typeText('E2E Item');
    await element(by.text('Add Item')).tap();
    
    await expect(element(by.text('E2E Item'))).toBeVisible();
  });
});
```

## Sample Data (if applicable)
For the mock API, you can use the following JSON format for items:
```json
[
  { "id": 1, "name": "Item 1" },
  { "id": 2, "name": "Item 2" }
]
```

## Evaluation Criteria
- Code correctness and functionality.
- Quality of tests written (unit and end-to-end).
- Code readability and structure.
- Proper use of React Native components and hooks.

## Submission Instructions
Please submit your solution as a zip file containing all the necessary files. Ensure the project can be run using the command `npm start` or `yarn start`. Include a README file with any additional setup instructions if necessary.