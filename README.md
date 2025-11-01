# N-queens-Problem
The n-queens puzzle is the problem of placing n queens on an n x n chessboard such that no two queens attack each other. Given an integer n, return all distinct solutions to the n-queens puzzle. You may return the answer in any order. Each solution contains a distinct board configuration of the n-queens' placement.
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> result = new ArrayList<>();
        char[][] board = new char[n][n];

        // Initialize the board with empty spaces ('.')
        for (int i = 0; i < n; i++) {
            Arrays.fill(board[i], '.');
        }

        backtrack(board, 0, result);
        return result;
    }

    private void backtrack(char[][] board, int row, List<List<String>> result) {
        int n = board.length;

        // Base case: If all queens are placed (reached the end of the board)
        if (row == n) {
            result.add(createBoardConfig(board));
            return;
        }

        // Try placing a queen in each column of the current row
        for (int col = 0; col < n; col++) {
            if (isSafe(board, row, col)) {
                // Place the queen
                board[row][col] = 'Q';
                // Recurse to the next row
                backtrack(board, row + 1, result);
                // Backtrack: Remove the queen to explore other possibilities
                board[row][col] = '.';
            }
        }
    }

    // Checks if placing a queen at (row, col) is safe
    private boolean isSafe(char[][] board, int row, int col) {
        int n = board.length;

        // Check current column (upwards)
        for (int i = 0; i < row; i++) {
            if (board[i][col] == 'Q') {
                return false;
            }
        }

        // Check upper-left diagonal
        for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
            if (board[i][j] == 'Q') {
                return false;
            }
        }

        // Check upper-right diagonal
        for (int i = row - 1, j = col + 1; i >= 0 && j < n; i--, j++) {
            if (board[i][j] == 'Q') {
                return false;
            }
        }

        return true;
    }

    // Converts the char[][] board to a List<String> representation
    private List<String> createBoardConfig(char[][] board) {
        List<String> boardConfig = new ArrayList<>();
        for (char[] row : board) {
            boardConfig.add(new String(row));
        }
        return boardConfig;
    }
}
