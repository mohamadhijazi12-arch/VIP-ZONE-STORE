import React, {useState} from 'react';
import {View, Text, TextInput, TouchableOpacity, FlatList, StyleSheet, Alert} from 'react-native';
import ReactNativeBlobUtil from 'react-native-blob-util';
import Share from 'react-native-share';

const CODES = ['VIP-1111', 'VIP-2222'];
const GAMES = [
  {id: '1', name: 'GTA-V', size: '300 MB', url: 'PUT_IPA_LINK_HERE'},
  {id: '2', name: 'GTA-V Arabic', size: '300 MB', url: 'PUT_IPA_LINK_HERE'},
  {id: '3', name: 'Clash of Clans', size: '300 MB', url: 'PUT_IPA_LINK_HERE'},
  {id: '4', name: 'Mobile Legends', size: '300 MB', url: 'PUT_IPA_LINK_HERE'},
  {id: '5', name: 'GTA SA', size: '300 MB', url: 'PUT_IPA_LINK_HERE'},
];

export default function App() {
  const [code, setCode] = useState('');
  const [open, setOpen] = useState(false);
  const [progress, setProgress] = useState({});

  const download = async game => {
    const path = ReactNativeBlobUtil.fs.dirs.DocumentDir + '/' + game.name + '.ipa';
    try {
      await ReactNativeBlobUtil.config({path})
        .fetch('GET', game.url)
        .progress((received, total) => {
          setProgress(p => ({...p, [game.id]: Math.round((received / total) * 100)}));
        });
      await Share.open({url: 'file://' + path, type: 'application/octet-stream'});
    } catch (e) {
      Alert.alert('Error', 'Download failed');
    }
  };

  if (!open) {
    return (
      <View style={s.screen}>
        <Text style={s.logo}>VIP ZONE</Text>
        <Text style={s.sub}>Enter your activation code</Text>
        <TextInput style={s.input} value={code} onChangeText={setCode} placeholder="VIP-XXXX" placeholderTextColor="#888" autoCapitalize="characters" />
        <TouchableOpacity style={s.btn} onPress={() => CODES.includes(code.trim()) ? setOpen(true) : Alert.alert('Wrong code')}>
          <Text style={s.btnText}>Activate</Text>
        </TouchableOpacity>
      </View>
    );
  }

  return (
    <View style={s.screen}>
      <Text style={s.logo}>VIP ZONE</Text>
      <FlatList data={GAMES} keyExtractor={g => g.id} renderItem={({item}) => (
        <View style={s.card}>
          <View style={{flex: 1}}>
            <Text style={s.name}>{item.name}</Text>
            <Text style={s.sub}>{item.size}{progress[item.id] ? '  ' + progress[item.id] + '%' : ''}</Text>
          </View>
          <TouchableOpacity style={s.dl} onPress={() => download(item)}>
            <Text style={s.btnText}>Download</Text>
          </TouchableOpacity>
        </View>
      )} />
    </View>
  );
}

const s = StyleSheet.create({
  screen: {flex: 1, backgroundColor: '#0d0d14', padding: 24, paddingTop: 70},
  logo: {color: '#fff', fontSize: 34, fontWeight: 'bold', textAlign: 'center', marginBottom: 10},
  sub: {color: '#aaa', textAlign: 'center', marginBottom: 16},
  input: {backgroundColor: '#1c1c28', color: '#fff', borderRadius: 14, padding: 16, fontSize: 18, textAlign: 'center', marginBottom: 16},
  btn: {backgroundColor: '#7c3aed', borderRadius: 14, padding: 16},
  btnText: {color: '#fff', fontWeight: 'bold', textAlign: 'center'},
  card: {flexDirection: 'row', alignItems: 'center', backgroundColor: '#1c1c28', borderRadius: 16, padding: 16, marginBottom: 12},
  name: {color: '#fff', fontSize: 18, fontWeight: 'bold'},
  dl: {backgroundColor: '#7c3aed', borderRadius: 12, paddingVertical: 10, paddingHorizontal: 16},
});
