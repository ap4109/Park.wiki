import React, { useState, useEffect, useRef } from 'react';
import { ScrollView } from 'react-native';
import { Canvas } from 'react-native-canvas';

const IMAGE_WIDTH = 200;
const IMAGE_HEIGHT = 200;

const CanvasWithServerImages = () => {
  const [images, setImages] = useState([]);
  const canvasRef = useRef(null);

  useEffect(() => {
    fetch('https://your-api-endpoint.com/images')
      .then(response => response.json())
      .then(data => {
        setImages(data);
      })
      .catch(error => console.error(error));
  }, []);

  useEffect(() => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');

    const renderImages = async () => {
      for (let i = 0; i < images.length; i++) {
        const img = new Image();
        img.src = images[i].src;
        await img.decode();
        ctx.drawImage(img, images[i].x, images[i].y, IMAGE_WIDTH, IMAGE_HEIGHT);
      }
    };

    renderImages();
  }, [images]);

  const handleScroll = (event) => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');

    // Clear the canvas
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Calculate the new y-coordinates for the images
    const deltaY = event.nativeEvent.contentOffset.y;
    const newImages = images.map((image) => {
      return {
        ...image,
        y: image.y - deltaY,
      };
    });

    // Set the new images state
    setImages(newImages);
  };

  return (
    <ScrollView onScroll={handleScroll}>
      <Canvas ref={canvasRef} style={{ flex: 1 }} />
    </ScrollView>
  );
};

export default CanvasWithServerImages;
