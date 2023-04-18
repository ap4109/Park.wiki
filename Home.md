import React, { useRef, useState } from 'react';
import { View, ScrollView } from 'react-native';
import { Canvas } from 'react-native-canvas';

const ITEM_WIDTH = 100;
const ITEM_HEIGHT = 100;
const ITEM_MARGIN = 10;
const LIST_PADDING = 20;

const CanvasScrollList = () => {
  const canvasRef = useRef(null);
  const scrollViewRef = useRef(null);
  const [scrollPosition, setScrollPosition] = useState(0);

  const handleTouchMove = (e) => {
    const scrollView = scrollViewRef.current;
    const { clientX, clientY } = e.nativeEvent;

    // Calculate the new scroll position
    const newPosition = scrollPosition + scrollView.width / 2 - clientX;

    // Update the scroll position
    setScrollPosition(newPosition);
  };

  const renderListItems = (ctx) => {
    const itemCount = 10;
    let x = LIST_PADDING;

    for (let i = 0; i < itemCount; i++) {
      // Calculate the position of the item based on the scroll position
      const itemX = x - scrollPosition;

      // Draw the item
      ctx.fillStyle = '#ccc';
      ctx.fillRect(itemX, LIST_PADDING, ITEM_WIDTH, ITEM_HEIGHT);

      // Update the x position for the next item
      x += ITEM_WIDTH + ITEM_MARGIN;
    }
  };

  return (
    <View style={{ flex: 1 }}>
      <ScrollView
        ref={scrollViewRef}
        horizontal={true}
        style={{ flex: 1 }}
        contentContainerStyle={{ padding: LIST_PADDING }}
      >
        <Canvas
          ref={canvasRef}
          width={ITEM_WIDTH * 10 + ITEM_MARGIN * 9 + LIST_PADDING * 2}
          height={ITEM_HEIGHT + LIST_PADDING * 2}
          onTouchMove={handleTouchMove}
          onDraw={renderListItems}
          style={{
            position: 'absolute',
            top: 0,
            left: 0,
            transform: [{ translateX: scrollPosition }],
          }}
        />
      </ScrollView>
    </View>
  );
};

export default CanvasScrollList;
