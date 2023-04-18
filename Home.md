import React, { useRef } from 'react';
import { ScrollView, StyleSheet } from 'react-native';
import Canvas, { Image } from 'react-native-canvas';

const images = [
  { src: 'https://example.com/image1.png', width: 200, height: 200 },
  { src: 'https://example.com/image2.png', width: 200, height: 200 },
  { src: 'https://example.com/image3.png', width: 200, height: 200 },
  // add more images here...
];

const styles = StyleSheet.create({
  scrollViewContentContainer: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'flex-start',
  },
});

const MyComponent = () => {
  const canvasRef = useRef(null);

  const handleTouchMove = (e) => {
    const scrollX = e.nativeEvent.locationX;
    scrollViewRef.current.scrollTo({ x: scrollX });
  };

  return (
    <ScrollView
      horizontal={true}
      contentContainerStyle={styles.scrollViewContentContainer}
      ref={scrollViewRef}
    >
      <Canvas ref={canvasRef} onTouchMove={handleTouchMove}>
        {images.map((image, index) => (
          <Image
            key={index}
            src={image.src}
            x={index * image.width}
            y={0}
            width={image.width}
            height={image.height}
          />
        ))}
      </Canvas>
    </ScrollView>
  );
};
