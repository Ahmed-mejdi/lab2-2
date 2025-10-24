# Cross-Platform Mobile App Development Tutorial (React Native and Flutter Side by Side) - Part 2

This is the second part of the tutorial that teaches both **React Native** and **Flutter** side by side, allowing you to build the same app in both frameworks.

## Table of Contents

1. Introduction to React Native and Flutter
2. Development Environment Setup
3. Project Structure and Fundamentals
4. UI Components and Styling
5. Building the Notes App
6. **Database Integration with Appwrite** ⬅️ You are here
7. Authentication
8. Deployment and Publishing

---

## 6. Database Integration with Appwrite

Now we'll move into database integration using Appwrite for both our React Native and Flutter apps. This section will cover setting up Appwrite, configuring the SDK, and implementing CRUD (Create, Read, Update, Delete) operations for our notes app.

### 6.1 Understanding Appwrite

#### What is Appwrite?

Appwrite is an open-source backend server that provides ready-to-use APIs for building web and mobile applications. It offers authentication, database, storage, and other essential backend services, making it an excellent choice for developers who want to focus on building the frontend while having a robust backend system.

**Key features of Appwrite:**
- Authentication and user management
- Database collections and documents
- File storage
- Serverless functions
- Realtime subscriptions
- REST and SDK APIs

### 6.2 Appwrite Project and Database Setup

Let's set up our Appwrite project for both React Native and Flutter applications.

#### React Native Setup

1. First, create an account on [Appwrite](https://appwrite.io) if you don't have one already.
2. Create a new project called **"NotesApp"**.
3. Navigate to the **"Database"** section and create a new database called **"NotesDB"**.
4. Inside the database, create a collection called **"notes"** with the following attributes:
   - `title` (string, required)
   - `content` (string, required)
   - `userId` (string, required)
   - `createdAt` (datetime, required)
   - `updatedAt` (datetime, required)
5. Configure collection permissions to allow read and write access to authenticated users.
6. Create indexes for faster querying:
   - Create an index on the `userId` field for filtering notes by user.
   - Create an index on the `createdAt` field for sorting.

#### Flutter Setup

The Appwrite setup process remains identical for Flutter as it is platform-independent:

1. Create the same **"NotesApp"** project.
2. Create **"NotesDB"** database.
3. Create the **"notes"** collection with the same structure and indexes.

### 6.3 Environment Variables

Managing environment variables is crucial for keeping sensitive information like API keys separate from your code.

#### React Native Environment Variables

Let's set up environment variables in our React Native app:

```bash
# Install the necessary package
npm install react-native-dotenv
```

Create a `.env` file in your project root:

```env
APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
APPWRITE_PROJECT_ID=your-project-id
APPWRITE_DATABASE_ID=your-database-id
APPWRITE_COLLECTION_ID=your-collection-id
```

Now, configure babel to use these environment variables:

```javascript
// babel.config.js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ["babel-preset-expo"],
    plugins: [
      [
        "module:react-native-dotenv",
        {
          moduleName: "@env",
          path: ".env",
          blacklist: null,
          whitelist: null,
          safe: false,
          allowUndefined: true,
        },
      ],
    ],
  };
};
```

#### Flutter Environment Variables

In Flutter, we'll use the `flutter_dotenv` package:

```yaml
# Add to pubspec.yaml:
dependencies:
  flutter_dotenv: ^5.1.0
```

Create a `.env` file in your project root with the same variables as React Native:

```env
APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
APPWRITE_PROJECT_ID=your-project-id
APPWRITE_DATABASE_ID=your-database-id
APPWRITE_COLLECTION_ID=your-collection-id
```

Configure Flutter to include the `.env` file in assets:

```yaml
# pubspec.yaml
flutter:
  assets:
    - .env
```

Then load the environment variables in your `main.dart`:

```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

Future main() async {
  // Load environment variables before running the app
  await dotenv.load(fileName: ".env");
  runApp(MyApp());
}
```

### 6.4 Appwrite SDK Installation and Configuration

Let's install and configure the Appwrite SDK for both platforms.

#### React Native Appwrite SDK

Install the required packages:

```bash
npm install appwrite
```

Create a configuration file:

```javascript
// src/services/appwrite-config.js
import { Client } from "appwrite";
import { APPWRITE_ENDPOINT, APPWRITE_PROJECT_ID } from "@env";

// Initialize the Appwrite client
const client = new Client();

client.setEndpoint(APPWRITE_ENDPOINT).setProject(APPWRITE_PROJECT_ID);

export default client;
```

#### Flutter Appwrite SDK

Add Appwrite to your Flutter project:

```yaml
# pubspec.yaml
dependencies:
  appwrite: ^11.0.0
```

Create a configuration file:

```dart
// lib/services/appwrite_config.dart
import 'package:appwrite/appwrite.dart';
import 'package:flutter_dotenv/flutter_dotenv.dart';

// Initialize Appwrite client
Client getClient() {
  Client client = Client();
  return client
    .setEndpoint(dotenv.env['APPWRITE_ENDPOINT']!)
    .setProject(dotenv.env['APPWRITE_PROJECT_ID']!);
}
```

### 6.5 Database Service

Let's create services to interact with our Appwrite database.

#### React Native Database Service

```javascript
// src/services/database-service.js
import { Databases, Query } from "appwrite";
import client from "./appwrite-config";
import { APPWRITE_DATABASE_ID, APPWRITE_COLLECTION_ID } from "@env";

// Initialize the Databases SDK
const databases = new Databases(client);

// List all documents/notes in the collection
export const listDocuments = async (queries = []) => {
  try {
    // Fetch documents from the specified database and collection
    // 'queries' parameter allows filtering, sorting, and limiting results
    const response = await databases.listDocuments(
      APPWRITE_DATABASE_ID,
      APPWRITE_COLLECTION_ID,
      queries
    );
    // Return the documents array from the response
    return response.documents;
  } catch (error) {
    // Log and rethrow any errors that occur during the operation
    console.error("Error listing documents:", error);
    throw error;
  }
};
```

#### Flutter Database Service

```dart
// lib/services/database_service.dart
import 'package:appwrite/appwrite.dart';
import 'package:appwrite/models.dart';
import 'package:flutter_dotenv/flutter_dotenv.dart';
import 'appwrite_config.dart';

class DatabaseService {
  // Get the Appwrite client from our config
  final Client _client = getClient();
  late final Databases _databases;

  // Constructor initializes the Databases instance
  DatabaseService() {
    _databases = Databases(_client);
  }

  // List all documents/notes in the collection
  Future<List<Document>> listDocuments({List<String>? queries}) async {
    try {
      // Fetch documents from the specified database and collection
      final response = await _databases.listDocuments(
        databaseId: dotenv.env['APPWRITE_DATABASE_ID']!,
        collectionId: dotenv.env['APPWRITE_COLLECTION_ID']!,
        queries: queries,
      );
      // Return the documents list from the response
      return response.documents;
    } catch (e) {
      // Log and rethrow any errors
      print('Error listing documents: $e');
      throw e;
    }
  }
}
```

### 6.6 Note Service

Now, let's create a specialized service for our notes operations.

#### React Native Note Service

```javascript
// src/services/note-service.js
import { Query } from "appwrite";
import { listDocuments } from "./database-service";
import client from "./appwrite-config";
import { Databases, ID } from "appwrite";
import { APPWRITE_DATABASE_ID, APPWRITE_COLLECTION_ID } from "@env";

const databases = new Databases(client);

// Get all notes, potentially filtered by userId
export const getNotes = async (userId = null) => {
  try {
    // Create query array - initially empty
    const queries = [];

    // If userId is provided, add a filter to only get notes for that user
    if (userId) {
      queries.push(Query.equal("userId", userId));
    }

    // Add sorting by createdAt in descending order (newest first)
    queries.push(Query.orderDesc("createdAt"));

    // Use the listDocuments function from database-service
    const notes = await listDocuments(queries);
    return notes;
  } catch (error) {
    console.error("Error getting notes:", error);
    throw error;
  }
};

// Create a new note
export const createNote = async (data) => {
  try {
    // Add timestamps to the note data
    const noteData = {
      ...data,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
    };

    // Create a document in the database
    const response = await databases.createDocument(
      APPWRITE_DATABASE_ID,
      APPWRITE_COLLECTION_ID,
      ID.unique(), // Generate a unique ID
      noteData
    );

    return response;
  } catch (error) {
    console.error("Error creating note:", error);
    throw error;
  }
};

// Delete a note by ID
export const deleteNote = async (noteId) => {
  try {
    // Delete the document with the specified ID
    await databases.deleteDocument(
      APPWRITE_DATABASE_ID,
      APPWRITE_COLLECTION_ID,
      noteId
    );

    return true;
  } catch (error) {
    console.error("Error deleting note:", error);
    throw error;
  }
};

// Update an existing note
export const updateNote = async (noteId, data) => {
  try {
    // Add updated timestamp
    const noteData = {
      ...data,
      updatedAt: new Date().toISOString(),
    };

    // Update the document in the database
    const response = await databases.updateDocument(
      APPWRITE_DATABASE_ID,
      APPWRITE_COLLECTION_ID,
      noteId,
      noteData
    );

    return response;
  } catch (error) {
    console.error("Error updating note:", error);
    throw error;
  }
};
```

#### Flutter Note Service

```dart
// lib/services/note_service.dart
import 'package:appwrite/appwrite.dart';
import 'package:appwrite/models.dart';
import 'package:flutter_dotenv/flutter_dotenv.dart';
import 'appwrite_config.dart';

class NoteService {
  final Client _client = getClient();
  late final Databases _databases;

  NoteService() {
    _databases = Databases(_client);
  }

  // Get all notes, potentially filtered by userId
  Future<List<Document>> getNotes({String? userId}) async {
    try {
      // Create query list - initially empty
      List<String> queries = [];

      // If userId is provided, add a filter
      if (userId != null) {
        queries.add(Query.equal('userId', userId));
      }

      // Add sorting by createdAt descending
      queries.add(Query.orderDesc('createdAt'));

      // Fetch documents from the database
      final response = await _databases.listDocuments(
        databaseId: dotenv.env['APPWRITE_DATABASE_ID']!,
        collectionId: dotenv.env['APPWRITE_COLLECTION_ID']!,
        queries: queries,
      );

      return response.documents;
    } catch (e) {
      print('Error getting notes: $e');
      throw e;
    }
  }

  // Create a new note
  Future<Document> createNote(Map<String, dynamic> data) async {
    try {
      // Add timestamps to the note data
      final noteData = {
        ...data,
        'createdAt': DateTime.now().toIso8601String(),
        'updatedAt': DateTime.now().toIso8601String(),
      };

      // Create a document in the database
      final response = await _databases.createDocument(
        databaseId: dotenv.env['APPWRITE_DATABASE_ID']!,
        collectionId: dotenv.env['APPWRITE_COLLECTION_ID']!,
        documentId: ID.unique(), // Generate a unique ID
        data: noteData,
      );

      return response;
    } catch (e) {
      print('Error creating note: $e');
      throw e;
    }
  }

  // Delete a note by ID
  Future<bool> deleteNote(String noteId) async {
    try {
      // Delete the document with the specified ID
      await _databases.deleteDocument(
        databaseId: dotenv.env['APPWRITE_DATABASE_ID']!,
        collectionId: dotenv.env['APPWRITE_COLLECTION_ID']!,
        documentId: noteId,
      );

      return true;
    } catch (e) {
      print('Error deleting note: $e');
      throw e;
    }
  }

  // Update an existing note
  Future<Document> updateNote(String noteId, Map<String, dynamic> data) async {
    try {
      // Add updated timestamp
      final noteData = {
        ...data,
        'updatedAt': DateTime.now().toIso8601String(),
      };

      // Update the document in the database
      final response = await _databases.updateDocument(
        databaseId: dotenv.env['APPWRITE_DATABASE_ID']!,
        collectionId: dotenv.env['APPWRITE_COLLECTION_ID']!,
        documentId: noteId,
        data: noteData,
      );

      return response;
    } catch (e) {
      print('Error updating note: $e');
      throw e;
    }
  }
}
```

### 6.7 Fetch Notes from Screen Component

Now let's integrate our services with the UI to fetch and display notes.

#### React Native Notes Screen

```javascript
// src/screens/NotesScreen.js
import React, { useState, useEffect } from "react";
import {
  View,
  Text,
  FlatList,
  StyleSheet,
  ActivityIndicator,
} from "react-native";
import { getNotes } from "../services/note-service";
import NoteItem from "../components/NoteItem";

const NotesScreen = () => {
  const [notes, setNotes] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Function to fetch notes from the database
    const fetchNotes = async () => {
      try {
        setLoading(true);
        // Call the getNotes service function
        const fetchedNotes = await getNotes();
        // Update state with the fetched notes
        setNotes(fetchedNotes);
      } catch (err) {
        console.error("Error fetching notes:", err);
        setError("Failed to load notes. Please try again.");
      } finally {
        setLoading(false);
      }
    };

    // Call the fetch function when component mounts
    fetchNotes();
  }, []); // Empty dependency array means this runs once on mount

  // Show loading indicator while fetching data
  if (loading) {
    return (
      <View style={styles.centered}>
        <ActivityIndicator size="large" color="#0000ff" />
      </View>
    );
  }

  // Show error message if there was a problem
  if (error) {
    return (
      <View style={styles.centered}>
        <Text style={styles.errorText}>{error}</Text>
      </View>
    );
  }

  // Render the list of notes
  return (
    <View style={styles.container}>
      <Text style={styles.title}>My Notes</Text>
      <FlatList
        data={notes}
        keyExtractor={(item) => item.$id}
        renderItem={({ item }) => <NoteItem note={item} />}
        contentContainerStyle={styles.listContent}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
    backgroundColor: "#f5f5f5",
  },
  title: {
    fontSize: 24,
    fontWeight: "bold",
    marginBottom: 16,
    color: "#333",
  },
  listContent: {
    paddingBottom: 20,
  },
  centered: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
  },
  errorText: {
    color: "red",
    fontSize: 16,
    textAlign: "center",
  },
});

export default NotesScreen;
```

#### Flutter Notes Screen

```dart
// lib/screens/notes_screen.dart
import 'package:flutter/material.dart';
import 'package:appwrite/models.dart';
import '../services/note_service.dart';
import '../widgets/note_item.dart';

class NotesScreen extends StatefulWidget {
  const NotesScreen({Key? key}) : super(key: key);

  @override
  _NotesScreenState createState() => _NotesScreenState();
}

class _NotesScreenState extends State<NotesScreen> {
  final NoteService _noteService = NoteService();
  List<Document> _notes = [];
  bool _isLoading = true;
  String? _error;

  @override
  void initState() {
    super.initState();
    // Fetch notes when the screen initializes
    _fetchNotes();
  }

  // Function to fetch notes from the database
  Future<void> _fetchNotes() async {
    try {
      setState(() {
        _isLoading = true;
        _error = null;
      });

      // Call the getNotes service function
      final fetchedNotes = await _noteService.getNotes();

      // Update state with the fetched notes
      setState(() {
        _notes = fetchedNotes;
        _isLoading = false;
      });
    } catch (e) {
      print('Error fetching notes: $e');
      setState(() {
        _error = 'Failed to load notes. Please try again.';
        _isLoading = false;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    // Show loading indicator while fetching data
    if (_isLoading) {
      return const Center(
        child: CircularProgressIndicator(),
      );
    }

    // Show error message if there was a problem
    if (_error != null) {
      return Center(
        child: Text(
          _error!,
          style: const TextStyle(color: Colors.red, fontSize: 16),
        ),
      );
    }

    // Render the list of notes
    return Scaffold(
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text(
              'My Notes',
              style: TextStyle(
                fontSize: 24,
                fontWeight: FontWeight.bold,
                color: Colors.black87,
              ),
            ),
            const SizedBox(height: 16),
            Expanded(
              child: ListView.builder(
                itemCount: _notes.length,
                itemBuilder: (context, index) {
                  return NoteItem(note: _notes[index]);
                },
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

### 6.8 Add Note to Database

Now let's implement the functionality to create new notes.

#### React Native Add Note

Complete code can be found in `react-native/src/components/AddNoteModal.js` and updated `NotesScreen.js`.

**Key features:**
- Modal-based form for adding notes
- Form validation
- Optimistic UI updates
- Error handling

#### Flutter Add Note

Complete code can be found in `flutter/lib/widgets/add_note_modal.dart` and updated `notes_screen.dart`.

**Key features:**
- Dialog-based form for adding notes
- Form validation
- Optimistic UI updates
- Error handling

### 6.9 Delete Notes

Implemented in both React Native and Flutter with:
- Confirmation dialogs
- Optimistic UI updates
- Error handling with user feedback
- Loading states

See `NoteItem.js` (React Native) and `note_item.dart` (Flutter) for complete implementations.

### 6.10 Update Notes

Edit functionality allows users to modify existing notes with:
- Pre-populated forms with existing data
- Validation
- Optimistic updates
- Timestamp tracking

See `EditNoteModal.js` (React Native) and `edit_note_modal.dart` (Flutter) for complete implementations.

---

## React Native vs Flutter Comparison

| Feature | React Native | Flutter |
|---------|--------------|---------|
| **Language** | JavaScript/TypeScript | Dart |
| **UI Rendering** | Uses native components via bridge | Custom rendering engine (Skia) |
| **Performance** | Good, but bridge can cause overhead | Excellent, close to native |
| **Development Speed** | Fast with hot reload | Fast with hot reload |
| **Component Library** | Mix of native and custom components | Material Design and Cupertino widgets |
| **Learning Curve** | Moderate (familiar for web devs) | Moderate (Dart is similar to many languages) |
| **Community Support** | Very large, mature ecosystem | Growing rapidly, strong Google support |
| **App Size** | Smaller | Larger due to embedded runtime |
| **Code Reuse** | ~90% between platforms | ~90% between platforms |
| **State Management** | Many options (Redux, Context, MobX) | Many options (Provider, Riverpod, Bloc) |
| **Integration with Native** | Through native modules | Through platform channels |
| **Build Process** | Expo or manual native builds | Flutter CLI |
| **Hot Reload** | Yes | Yes |
| **Development Tools** | Various | Flutter DevTools |
| **Testing Framework** | Jest, React Testing Library | Flutter Test |
| **Backend Integration** | Any REST/GraphQL API | Any REST/GraphQL API |
| **Navigation** | React Navigation, others | Navigator 2.0, GoRouter |
| **Animation** | Animated API, Reanimated | Flutter Animation framework |

---

## Project Structure

```
lab2-2/
├── react-native/
│   ├── src/
│   │   ├── services/
│   │   │   ├── appwrite-config.js
│   │   │   ├── database-service.js
│   │   │   └── note-service.js
│   │   ├── screens/
│   │   │   └── NotesScreen.js
│   │   └── components/
│   │       ├── NoteItem.js
│   │       ├── AddNoteModal.js
│   │       └── EditNoteModal.js
│   ├── .env.example
│   ├── babel.config.js
│   └── package.json
│
└── flutter/
    ├── lib/
    │   ├── services/
    │   │   ├── appwrite_config.dart
    │   │   ├── database_service.dart
    │   │   └── note_service.dart
    │   ├── screens/
    │   │   └── notes_screen.dart
    │   ├── widgets/
    │   │   ├── note_item.dart
    │   │   ├── add_note_modal.dart
    │   │   └── edit_note_modal.dart
    │   └── main.dart
    ├── .env.example
    └── pubspec.yaml
```

---

## Getting Started

### React Native

1. **Install dependencies:**
   ```bash
   cd react-native
   npm install
   ```

2. **Configure environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your Appwrite credentials
   ```

3. **Run the app:**
   ```bash
   npm start
   ```

### Flutter

1. **Install dependencies:**
   ```bash
   cd flutter
   flutter pub get
   ```

2. **Configure environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your Appwrite credentials
   ```

3. **Run the app:**
   ```bash
   flutter run
   ```

---

## Key Learnings

1. **Environment Management:** Both frameworks use `.env` files for configuration, but with different packages.

2. **Async Operations:** React Native uses promises and async/await, while Flutter uses Futures.

3. **State Management:** React Native uses hooks (useState, useEffect) while Flutter uses StatefulWidget with setState.

4. **UI Patterns:** React Native uses modals, while Flutter commonly uses dialogs.

5. **Error Handling:** Both frameworks require try-catch blocks for async operations.

---

## Next Steps

In **Part 3**, we'll cover:
- User authentication with Appwrite
- Securing notes with user-specific access
- Session management
- Login and registration screens

---

## Conclusion

Whether you choose React Native or Flutter for your mobile development needs, both frameworks provide excellent tools for building cross-platform applications. The side-by-side approach shows how similar concepts are implemented differently in each framework, which should help you transfer knowledge between them and make informed decisions about which one to use for your projects.

---

## Resources

- [Appwrite Documentation](https://appwrite.io/docs)
- [React Native Documentation](https://reactnative.dev/)
- [Flutter Documentation](https://flutter.dev/)
- [Expo Documentation](https://docs.expo.dev/)

---

**Happy Coding! 🚀**
