
import React, { useState, useEffect } from 'react';
import { View, FlatList, Image, StyleSheet, Dimensions, TouchableOpacity } from 'react-native';

interface ImageObject {
  id: string;
  image: string;
}

const ImageList: React.FC = () => {
  const [images, setImages] = useState<ImageObject[]>([]);
  const [selectedImage, setSelectedImage] = useState<string | null>(null);

  useEffect(() => {
    // fetch your images and set them in state
    const fetchedImages: ImageObject[] = [
      { id: '1', image: 'https://example.com/image1.jpg' },
      { id: '2', image: 'https://example.com/image2.jpg' },
      { id: '3', image: 'https://example.com/image3.jpg' },
      // ...
    ];
    setImages(fetchedImages);
  }, []);

  const handleImagePress = (id: string) => {
    setSelectedImage(id);
  };

  const renderItem = ({ item }: { item: ImageObject }) => {
    return (
      <TouchableOpacity onPress={() => handleImagePress(item.id)}>
        <Image style={styles.image} source={{ uri: item.image }} />
      </TouchableOpacity>
    );
  };

  return (
    <View style={styles.container}>
      <FlatList
        horizontal
        data={images}
        renderItem={renderItem}
        keyExtractor={(item) => item.id}
      />
      {selectedImage && (
        <View style={styles.modal}>
          <Image style={styles.modalImage} source={{ uri: selectedImage }} />
        </View>
      )}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  image: {
    width: Dimensions.get('window').width / 3,
    height: Dimensions.get('window').width / 3,
    margin: 5,
  },
  modal: {
    position: 'absolute',
    top: 0,
    left: 0,
    bottom: 0,
    right: 0,
    backgroundColor: 'rgba(0, 0, 0, 0.5)',
    justifyContent: 'center',
    alignItems: 'center',
  },
  modalImage: {
    width: Dimensions.get('window').width - 20,
    height: Dimensions.get('window').height - 20,
    resizeMode: 'contain',
  },
});

export default ImageList;
