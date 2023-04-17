 import React, { useRef, useEffect } from 'react';
import { StyleSheet, View, Image } from 'react-native';
import { Canvas } from 'react-native-canvas';

interface ImageData {
  id: number;
  src: number;
  x: number;
  y: number;
}

const images: ImageData[] = [
  { id: 1, src: require('./assets/image1.jpg'), x: 50, y: 50 },
  { id: 2, src: require('./assets/image2.jpg'), x: 100, y: 100 },
  { id: 3, src: require('./assets/image3.jpg'), x: 150, y: 150 },
  // add more images as required
];

const ImageList: React.FC = () => {
  const canvasRef = useRef<Canvas>(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    const context = canvas.getContext('2d');

    images.forEach((item) => {
      const img = new Image();
      img.src = item.src;
      img.onload = () => {
        context.drawImage(img, item.x, item.y);
      };
    });
  }, []);

  return (
    <View style={styles.container}>
      <Canvas ref={canvasRef} style={styles.canvas} />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  canvas: {
    flex: 1,
  },
});

export default ImageList;
