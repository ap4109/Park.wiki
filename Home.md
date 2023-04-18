import React, { useRef, useEffect } from 'react';
import { View, ScrollView } from 'react-native';
import { Canvas } from 'react-native-canvas';

const CANVAS_WIDTH = 500;
const CANVAS_HEIGHT = 500;
const IMAGE_WIDTH = 100;
const IMAGE_HEIGHT = 100;
const NUM_IMAGES = 10;
const SCROLLBAR_WIDTH = 10;

const CanvasWithScrollableImages = () => {
  const canvasRef = useRef(null);
  const imagesRef = useRef([]);

  useEffect(() => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');
    const images = imagesRef.current;

    // Draw the images
    for (let i = 0; i < NUM_IMAGES; i++) {
      const image = new Image();
      image.src = `https://source.unsplash.com/random/${IMAGE_WIDTH}x${IMAGE_HEIGHT}`;
      images.push(image);
      image.onload = () => {
        ctx.drawImage(image, 0, i * IMAGE_HEIGHT, IMAGE_WIDTH, IMAGE_HEIGHT);
      };
    }
  }, []);

  const handleTouchMove = (e) => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');

    // Get the current scroll position
    const { scrollTop } = e.nativeEvent;

    // Clear the canvas
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Draw the images at the correct positions
    imagesRef.current.forEach((image, i) => {
      const y = i * IMAGE_HEIGHT - scrollTop;
      if (y > -IMAGE_HEIGHT && y < CANVAS_HEIGHT) {
        ctx.drawImage(image, 0, y, IMAGE_WIDTH, IMAGE_HEIGHT);
      }
    });

    // Draw the scrollbar
    const scrollbarHeight = CANVAS_HEIGHT * CANVAS_HEIGHT / (NUM_IMAGES * IMAGE_HEIGHT);
    const scrollbarTop = scrollTop * (CANVAS_HEIGHT - scrollbarHeight) / (NUM_IMAGES * IMAGE_HEIGHT - CANVAS_HEIGHT);
    ctx.fillStyle = 'rgba(0, 0, 0, 0.5)';
    ctx.fillRect(CANVAS_WIDTH - SCROLLBAR_WIDTH, scrollbarTop, SCROLLBAR_WIDTH, scrollbarHeight);
  };

  return (
    <ScrollView style={{ flex: 1 }}>
      <View style={{ width: CANVAS_WIDTH, height: CANVAS_HEIGHT }}>
        <Canvas ref={canvasRef} width={CANVAS_WIDTH} height={NUM_IMAGES * IMAGE_HEIGHT} onTouchMove={handleTouchMove} />
      </View>
    </ScrollView>
  );
};

export default CanvasWithScrollableImages;
